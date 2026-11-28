# Vigilo System Architecture and Overview

## 1. Overview

Vigilo is a distributed, real-time urban crowd dynamics, pedestrian safety, and public space monitoring platform. The system combines on-premises edge computer vision, cloud-based geospatial routing, reverse video streaming, and passenger-facing web and mobile applications.

The platform is designed to provide real-time crowd density analysis, bottleneck surge detection, and location-restricted live video streams to improve situational awareness for commuters, pedestrians, and station operators.

---

## 2. Core System Components

The Vigilo ecosystem consists of five interoperable repositories:

### A. Vigilo Edge API (`vigilo-edge-api`)
- Role: On-premises edge intelligence node.
- Tech Stack: Python, FastAPI, YOLOv8 (Ultralytics), OpenCV, NumPy.
- Key Capabilities:
  - Ingests multiple video sources (RTSP, local USB, HTTP mobile streams).
  - Performs real-time pedestrian detection, optical flow tracking, and spatial clustering.
  - Calculates spatial crowd metrics: headcount, density per megapixel, dense cluster hulls (>=6 people), and group huddles (3-5 people).
  - Evaluates crowd surge probability using spatial density and flow velocity.
  - Connects to the Cloud Geo Server over an outbound reverse WebSocket connection (`/ws/edge`), pushing telemetry and video frames without requiring open inbound firewall ports.

### B. Vigilo Cloud Geo Server (`vigilo-geo-server`)
- Role: Central geospatial registry and stream coordinator.
- Tech Stack: Python, FastAPI, Redis / In-Memory Store, MediaMTX.
- Key Capabilities:
  - Maintains a real-time registry of connected edge nodes and camera coordinates.
  - Matches passenger GPS coordinates to the nearest active camera using Haversine distance calculations and a 15-meter hysteresis buffer.
  - Enforces strict proximity geofencing (default 500m radius, hard cap 2000m). Requests from outside the geofence are denied (HTTP 403/404).
  - Issues short-lived HMAC-signed stream tokens (60s TTL) to authorized nearby clients.
  - Runs an automated idle stream reaper: terminates edge camera streams if no passenger heartbeat is received within 30 seconds.

### C. Vigilo Admin Interface (`vigilo-admin-interface`)
- Role: Operational control dashboard for station managers and facility administrators.
- Tech Stack: React, Vite, Tailwind CSS, Lucide Icons.
- Key Capabilities:
  - Real-time camera registry management (add, edit, calibrate GPS coordinates and zones).
  - Live system diagnostics, CPU/memory telemetry, and FPS monitoring.
  - Cloud synchronization inspection: inspects payloads relayed to the central Geo Server.

### D. Vigilo Web Interface (`vigilo-user-interface`)
- Role: Browser-based portal for commuters and pedestrians.
- Tech Stack: Next.js (App Router), React, Tailwind CSS.
- Key Capabilities:
  - Acquires browser GPS location to locate nearby station and street feeds.
  - Enforces geofence validation: displays an "Out of Range" privacy shield if the user is further than 500 meters from any camera.
  - Displays real-time crowd dynamics: surge risk index, pedestrian count, density heatmaps, and live video.

### E. Vigilo Android App (`vigilo-user-app`)
- Role: Native mobile companion application for pedestrians and transit users.
- Tech Stack: Kotlin, Jetpack Compose, Material 3, OkHttp, Coroutines.
- Key Capabilities:
  - Full Material 3 design with Android 12+ dynamic wallpaper theming (Monet engine) and Android 13+ themed app icons.
  - High-performance, zero-allocation MJPEG streaming pipeline: chunked ring buffer parsing and direct hardware canvas rendering for smooth 25-30 FPS playback.
  - GPS Proximity Auto-Routing: detects user location, queries nearest camera, displays walking distance, and provides a one-tap Google Maps intent.
  - Strict geofence protection: automatically suppresses video playback and listings when outside the 500-meter zone.
  - Compact 54dp floating pill navigation bar with 24dp bottom clearance.

---

## 3. Data Flow and Network Topology

1. Camera Stream Ingestion:
   Local cameras stream to `vigilo-edge-api`.
2. Edge AI Processing:
   YOLOv8 and tracking models process frames locally, generating crowd telemetry.
3. Cloud Relay:
   `vigilo-edge-api` establishes an outbound WebSocket connection to `vigilo-geo-server` (`/ws/edge`). It registers its node and sends periodic telemetry and on-demand video frames.
4. Client Proximity Verification:
   A mobile or web client sends its GPS coordinates (`lat`, `lon`) to `vigilo-geo-server`.
   - If distance <= 500m: Server returns nearest camera metadata and a short-lived stream token.
   - If distance > 500m: Server denies access with HTTP 404/403.
5. On-Demand Stream Delivery:
   When an authorized client requests a stream, `vigilo-geo-server` signals the edge node to begin streaming. Client heartbeats every 10 seconds keep the stream alive. When clients leave or disconnect, the stream reaper stops transmission.

---

## 4. Key Privacy and Security Safeguards

- Proximity Geofencing: Public camera footage is restricted to nearby users to prevent remote surveillance or unauthorized viewing from distant locations.
- Zero Inbound Ports: Edge installations do not expose public IP addresses or open inbound ports; all cloud communication uses outbound TLS/WebSocket tunnels.
- Bandwidth Conservation: Edge nodes remain in standby and transmit video frames only when an authorized nearby user is actively viewing.
- Ephemeral Tokens: Access tokens expire after 60 seconds unless renewed with live GPS verification.
