# Patrol360 Backend REST API Engine

Production-grade PHP REST API backend for the **Patrol360 Mobile Police Vehicle Intelligence System**. Mounts on-board NVIDIA Jetson edge surveillance vans, processing 360° multi-camera live video feeds and providing centralized synchronization with State Police Headquarters.

---

## 1. System Architecture & Tech Stack

- **Runtime:** PHP 8.2+ / 8.5+ with PDO MySQL & OpenSSL
- **Database:** MySQL 8.0 / MariaDB on XAMPP (`patrol360_db`)
- **Web Server:** Apache with `mod_rewrite` enabled
- **Authentication & RBAC:** JWT (JSON Web Tokens) using `firebase/php-jwt`
- **Roles:**
  - `admin`: Super Admin / Commissionerate officer with full CRUD, user provisioning, audit inspection, and watchlist imports.
  - `user`: In-vehicle patrol officer / field operator with live data ingest, telemetry breadcrumbs, alert acknowledgements, and human-in-the-loop (HITL) review.
- **Reporting & Intelligence:**
  - `dompdf/dompdf`: Printable Police Incident Dossiers with legal headers, timestamp hashes, and officer signature blocks.
  - `phpoffice/phpspreadsheet`: Multi-tab Excel audit logs and watchlist import/export.
- **Critical Alerts:**
  - `phpmailer/phpmailer`: High-priority alert dispatcher for CRITICAL stolen vehicle spots and armed weapon threats.
- **Automated Testing:**
  - `phpunit/phpunit` 10.5+ suite for JWT, validation, database schema, and export integrations.

---

## 2. Directory Structure

```
backend/
├── config/
│   ├── app.php                       # App, JWT secret, CORS & Mail settings
│   └── database.php                  # MySQL PDO credentials
├── database/
│   ├── schema.sql                    # Full 13-table DDL schema
│   └── setup_db.php                  # Database migration & seed runner
├── public/
│   ├── .htaccess                     # Apache clean URL routing
│   └── index.php                     # Front controller & route registrations
├── src/
│   ├── Database.php                  # PDO Singleton connection
│   ├── Router.php                    # REST router with params & middleware
│   ├── Controllers/
│   │   ├── AuthController.php        # JWT Login, Register, Profile
│   │   ├── UserController.php        # Admin User Management CRUD
│   │   ├── VehicleController.php     # Patrol Fleet Vehicles CRUD
│   │   ├── CameraController.php      # 360 Roof IP Cameras CRUD
│   │   ├── TelemetryController.php   # GPS Breadcrumbs & OBD-II data
│   │   ├── WatchlistVehicleController.php # Stolen Vehicles (ANPR) & Excel Export
│   │   ├── WatchlistPersonController.php  # Wanted Persons (FRS)
│   │   ├── EventAnprController.php   # Plate Scans & Automated Stolen Hits
│   │   ├── EventFrsController.php    # Face Recognition & HITL Review
│   │   ├── EventWeaponController.php # Weapon Threat Detection & Tactical Ack
│   │   ├── EventFireController.php   # Fire & Smoke Hazards & Brigade Dispatch
│   │   ├── EventCrowdController.php  # Junction Overcrowding & Thresholds
│   │   ├── ExportController.php      # Dompdf Incident PDF & PhpSpreadsheet XLSX
│   │   ├── MailerController.php      # PHPMailer Tactical Alerts
│   │   ├── GovSyncController.php     # Government Webhook API & Store-and-Forward Engine
│   │   └── DashboardController.php   # Aggregate Metrics & Compliance Audit
│   ├── Services/
│   │   └── GovWebhookService.php     # Central Government Ingestion cURL Client & Offline Outbox
│   ├── Helpers/
│   │   ├── JWTHandler.php            # Token encoding & verification
│   │   ├── Response.php              # Standard JSON format & pagination
│   │   └── Validator.php             # Input validation rules
│   └── Middleware/
│       ├── AuthMiddleware.php        # Bearer token & Admin guards
│       └── CorsMiddleware.php        # Preflight & Cross-Origin headers
├── tests/
│   ├── AuthTest.php
│   ├── DatabaseTest.php
│   ├── LibraryIntegrationTest.php
│   └── ValidatorTest.php
├── fleet.html                        # Fleet & 360° Camera Rig Manager Console
├── api_documentation.html            # Interactive Swagger-style REST API Console
├── db_sync.html                      # Local ⟷ Production Database Sync Console
├── composer.json
├── phpunit.xml
└── test_api_endpoints.php            # Automated E2E REST API verification
```

---

## 2.1 Web Consoles & Interactive Management Interfaces

| Console | URL Path | Purpose |
|---|---|---|
| **🚘 Fleet & 360° Camera Rig Manager** | `/fleet.html` or `/fleet` | Create vehicles, assign drivers, mount 360° roof cameras (FRONT, REAR, LEFT, RIGHT), and configure RTSP stream endpoints. |
| **⚡ Interactive Swagger API Tester** | `/api_documentation.html` or `/docs` | Complete REST API specification with 1-click authentication and live interactive test runners. |
| **🔄 Database Sync Center** | `/db_sync.html` or `/sync` | 13-table schema drift comparison, row counts, and selective push/pull synchronization between Local XAMPP and Production Hostinger. |

---

## 3. Dual-Environment Automatic Switching (Local vs Production)

The backend features **zero-configuration auto-detection**. It automatically detects whether it is running on your local machine or uploaded to **`https://sarsspl.com/patrol360/backend`**:

| Environment | Detected Host / Context | Database Name | Username | Password | API Base URL |
|---|---|---|---|---|---|
| **Local (XAMPP)** | `localhost`, `127.0.0.1`, Windows CLI | `patrol360_db` | `root` | *(empty)* | `http://localhost/vehicle_gov/backend/public` |
| **Production** | `sarsspl.com`, Linux Server | `u444388293_patrol360_db` | `u444388293_patrol360_db` | `AVav@@2026` | `https://sarsspl.com/patrol360/backend/public` |

> [!TIP]
> You do **not** need to manually edit config files before uploading via FTP/cPanel. Simply upload the `backend/` folder to `public_html/patrol360/backend`. The backend will automatically bind to the production database and rewrite URLs seamlessly.

---

## 3.1 React / Frontend Cross-Origin Resource Sharing (CORS)

The backend is pre-configured for modern Single Page Applications (React, Vite, Next.js, React Native):
- **Dynamic Origin Reflection:** Reflects the client's `Origin` header (`http://localhost:3000`, `http://localhost:5173`, etc.) while maintaining `Access-Control-Allow-Credentials: true` without violating W3C restrictions.
- **Preflight `OPTIONS` Acceleration:** Automatically intercepts preflight `OPTIONS` requests, returns `HTTP 204 No Content`, and injects `Access-Control-Max-Age: 86400` (caching preflight results in the browser for 24 hours to minimize roundtrips).
- **Dynamic Header Allowance:** Automatically permits custom headers (`Authorization`, `Content-Type`, `X-Requested-With`, `Accept`, `Cache-Control`, `X-Auth-Token`, etc.) and echoes `Access-Control-Request-Headers`.
- **Exposed Response Headers:** Exposes `Content-Length`, `Content-Disposition`, `Authorization`, `X-Total-Count`, and `Content-Type` so React state engines (Axios / Fetch) can read response metadata and download files directly.

---

## 4. Seeded Default Credentials

| Role | Email | Password | Permissions |
|---|---|---|---|
| **Admin** | `admin@police.gov.in` | `Admin@12345` | Full system control, user CRUD, audit logs |
| **Normal User** | `officer@police.gov.in` | `Officer@12345` | In-vehicle patrol operations, event logging, reviews |

---

## 5. Complete REST API Reference

Base URL (Local): `http://localhost/vehicle_gov/backend/public`  
Base URL (Production): `https://sarsspl.com/patrol360/backend/public`

### A. Authentication & Profile
- `POST /api/auth/login` - Authenticate and retrieve JWT Bearer token
- `POST /api/auth/register` - Create new officer account
- `GET /api/auth/me` - Current authenticated user details *(User/Admin)*
- `PUT /api/auth/profile` - Update own officer profile *(User/Admin)*

### B. User Management *(Admin Only)*
- `GET /api/users` - Paginated list of users
- `POST /api/users` - Create officer account (Step 1: Save officer credentials & details)
- `GET /api/users/:id` - Fetch single user
- `PUT /api/users/:id` - Update user role, station, status
- `DELETE /api/users/:id` - Delete user account
- `POST /api/users/:id/face-encoding` - Upload officer face photo & call Python AI microservice (`http://195.35.7.83:5051/generatefaceencoding_file`) to generate 512-D neural biometric face encoding in database (Step 2)
- `GET /api/users/:id/photo` - Fetch officer profile photo binary image

### C. Police Vehicles & Cameras
- `GET /api/vehicles` - List patrol vans with latest GPS telemetry *(User/Admin)*
- `POST /api/vehicles` - Add new patrol vehicle *(Admin)*
- `GET /api/vehicles/:id` - Vehicle details by numeric ID (e.g. `/api/vehicles/1`) or unique vehicle code (e.g. `/api/vehicles/PATROL_VAN_01`), returning latest GPS telemetry and all mounted cameras with dynamic `live_view_url` *(User/Admin)*
- `PUT /api/vehicles/:id` - Update vehicle profile *(Admin)*
- `DELETE /api/vehicles/:id` - Remove vehicle *(Admin)*
- `GET /api/cameras` - List 360 roof IP cameras with DVR credentials and generated `live_view_url` *(User/Admin)*
- `POST /api/cameras` - Register camera feed with DVR/RTSP credentials (`username`, `password`, `dvrname`, `ip`, `dvr_port`, `rtsp_port`, `channel`) *(Admin)*
- `GET /api/cameras/:id` - Camera stream details with `live_view_url` and `stream_url` *(User/Admin)*
- `GET /api/cameras/:id/stream` - **(Public / No Token Required)** Live MJPEG video stream proxy for camera feeds by numeric ID or hardware code (e.g. `1` or `CAM_01_FRONT`). Proxies stream in real-time from edge gateway `http://223.182.122.63:7000` to eliminate Mixed Content blocking and SSL protocol errors (`ERR_SSL_PROTOCOL_ERROR`) on HTTPS sites *(Public)*
- `GET /api/cameras/stream?name={user}-{pass}-{ip}-{port}-{dvrname}-{channel}` - **(Public / No Token Required)** Direct live MJPEG video stream proxy by DVR parameter string *(Public)*
- `PUT /api/cameras/:id` - Update camera resolution/RTSP/DVR config *(Admin)*
- `DELETE /api/cameras/:id` - Remove camera *(Admin)*

> **Live View Streaming Gateway URL Pattern**:
> ```text
> http://223.182.122.63:7000/?name={user}-{pass}-{ip}-{port}-{dvrname}-{channel}
> ```
> *Example*: `http://223.182.122.63:7000/?name=admin-ZTKBEV-223.182.122.63-554-Hikvision-1`

### D. Telemetry & GPS Tracking
- `GET /api/telemetry` - List vehicle breadcrumbs *(User/Admin)*
- `POST /api/telemetry` - Ingest GPS, speed, heading, voltage from vehicle *(User/Admin)*
- `GET /api/telemetry/latest/:vehicle_id` - Real-time latest location *(User/Admin)*

### E. Watchlists (Stolen Vehicles & Wanted Persons)
- `GET /api/watchlist/vehicles` - Stolen vehicles watchlist *(User/Admin)*
- `POST /api/watchlist/vehicles` - Add stolen vehicle FIR entry *(User/Admin)*
- `GET /api/watchlist/vehicles/check/:plate` - Check specific plate *(User/Admin)*
- `GET /api/watchlist/vehicles/export` - Export stolen watchlist as Excel `.xlsx` *(User/Admin)*
- `POST /api/watchlist/vehicles/import` - Import bulk watchlist from Excel *(Admin)*
- `GET /api/watchlist/vehicles/:id` - Single stolen vehicle record *(User/Admin)*
- `PUT /api/watchlist/vehicles/:id` - Update stolen vehicle *(User/Admin)*
- `DELETE /api/watchlist/vehicles/:id` - Delete stolen vehicle *(Admin)*
- `GET /api/watchlist/persons` - Wanted persons FRS watchlist (includes `has_embedding` flag) *(User/Admin)*
- `POST /api/watchlist/persons` - Register wanted person *(User/Admin)*
- `POST /api/watchlist/persons/:id/photo` - Upload & store watchlist person face photo (`image` / `photo` file or base64) *(User/Admin)*
- `GET /api/watchlist/persons/:id/photo` - Serve watchlist person photo binary *(Public)*
- `GET /api/watchlist/persons/:id` - Single wanted person *(User/Admin)*
- `PUT /api/watchlist/persons/:id` - Update person *(User/Admin)*
- `DELETE /api/watchlist/persons/:id` - Delete person *(Admin)*

### E2. Dedicated Wanted Suspects Section API (`/api/reports/wanted-suspects` & `/api/wanted-suspects`)
> **Data Source:** Backed dynamically by `ai_alerts` table filtered by `alerttype` (`Person`, `Person1`, `Wanted Suspect`, `FRS Watchlist`), returning full criminal dossier, live camera snapshot, and status tracking.
- `GET /api/reports/wanted-suspects` - List all wanted suspects with complete dossier, biometric confidence, FIR, bounty, associated vehicle, residential address, search, station filter, threat level filter, and summary stats *(Public / User)*
- `GET /api/reports/wanted-suspects/:id` - Full criminal dossier by `suspect_id` (e.g. `SUS-2026-001`) or numeric ID *(Public / User)*
- `POST /api/reports/wanted-suspects` - Add new wanted suspect alert directly into `ai_alerts` *(Public / Admin)*
- `PUT /api/reports/wanted-suspects/:id` - Update suspect dossier details or toggle status (`WANTED` / `APPREHENDED` -> `ai_alerts.status = 'O'` / `'C'`) *(Public / User)*
- `DELETE /api/reports/wanted-suspects/:id` - Remove suspect alert *(Public / Admin)*

### F. AI Detection Events (5 Core Edge Use Cases)
- **ANPR (Number Plates):**
  - `GET /api/events/anpr` - List plate scans *(User/Admin)*
  - `GET /api/events/anpr/stats` - Detection and hit rate stats *(User/Admin)*
  - `POST /api/events/anpr` - Ingest plate scan (Auto-matches against stolen database!) *(User/Admin)*
  - `GET /api/events/anpr/:id` - Single plate event *(User/Admin)*
  - `DELETE /api/events/anpr/:id` - Delete event *(Admin)*
- **FRS (Facial Recognition):**
  - `GET /api/events/frs` - List face detections *(User/Admin)*
  - `GET /api/events/frs/stats` - Review statistics *(User/Admin)*
  - `POST /api/events/frs` - Ingest face match *(User/Admin)*
  - `PUT /api/events/frs/:id/verify` - **Human-In-The-Loop review** (CONFIRMED / DISMISSED) *(User/Admin)*
  - `DELETE /api/events/frs/:id` - Delete event *(Admin)*
- **Weapons (Tactical Threats):**
  - `GET /api/events/weapons` - List weapon detections *(User/Admin)*
  - `POST /api/events/weapons` - Log weapon threat *(User/Admin)*
  - `PUT /api/events/weapons/:id/ack` - **Acknowledge threat alert** *(User/Admin)*
  - `DELETE /api/events/weapons/:id` - Delete event *(Admin)*
- **Dedicated Weapons Threats Section API (`/api/reports/weapons-threats` & `/api/reports/weapons-detection`):**
  > **Data Source:** Backed dynamically by `ai_alerts` table filtered by `alerttype` (`Handgun`, `Tactical Firearm`, `Combat Machete`, `Knife`, `Blade`, etc.), returning confidence score, mobile patrol car plate, camera channel, GPS telemetry, and response lifecycle.
  - `GET /api/reports/weapons-threats` (or `/api/reports/weapons-detection`, `/api/weapons-threats`) - Query all weapon threat detections from `ai_alerts` with YOLOv8 confidence score, patrol car registration plate, camera channel, GPS location, threat level, status (`DISPATCHED`, `INVESTIGATING`, `NEUTRALIZED`), and summary KPI stats *(Public / User)*
  - `GET /api/reports/weapons-threats/stats` (or `/api/reports/weapons-detection/stats`) - Aggregated threat metrics: total detections, active dispatches, critical threats, firearms count, blades count *(Public / User)*
  - `GET /api/reports/weapons-threats/:id` - Detailed incident log with AI detection snapshot & bounding box *(Public / User)*
  - `POST /api/reports/weapons-threats` - Log weapon threat alert directly into `ai_alerts` *(Public / Edge)*
  - `PUT /api/reports/weapons-threats/:id/status` - Advance or toggle response status (`DISPATCHED` -> `INVESTIGATING` -> `NEUTRALIZED` -> `ai_alerts.status = 'O'` / `'A'` / `'C'`) *(Public / Officer)*
  - `PUT /api/reports/weapons-threats/:id` - Update incident details *(Public / Officer)*
  - `DELETE /api/reports/weapons-threats/:id` - Delete incident log *(Public / Admin)*
- **Fire & Smoke Hazards:**
  - `GET /api/events/fire` - List fire hazards *(User/Admin)*
  - `POST /api/events/fire` - Ingest fire/smoke alert *(User/Admin)*
  - `PUT /api/events/fire/:id/notify-brigade` - Dispatch fire brigade flag *(User/Admin)*
  - `DELETE /api/events/fire/:id` - Delete event *(Admin)*
- **Crowd Analytics & Junction Overcrowding:**
  - `GET /api/events/crowd` - List crowd measurements *(User/Admin)*
  - `POST /api/events/crowd` - Ingest head count & threshold alert *(User/Admin)*
  - `DELETE /api/events/crowd/:id` - Delete event *(Admin)*

### F2. Real-Time AI Edge Alerts (`ai_alerts` Table) - Public & Field Pipelines
- `POST /api/ai-alerts` or `POST /api/alerts/ai` - **(Public / No Token Required)** Ingest edge AI alert with `vehicle_id`, `camera_id`, `lat`, `lon`, `createtime`, `alerttype`, `scanned_vehicle_numberplate` (detected vehicle license plate), `vehicle_number` (patrol van registration number, e.g. `GJ01HW1517`), `number_of_person` (detected person/crowd headcount), `confidence` (AI model confidence score e.g. 95.5), `File_loc` (Base64 JPEG/PNG image automatically converted to date-partitioned physical file in `/uploads/alerts/YYYY/MM/DD/` and stored as relative path, or direct URL), `incident_clip` (multipart file upload, Base64 video + optional `incident_clip_filename`, or direct URL saved under `/uploads/videos/YYYY/MM/DD/` keeping original filename without renaming), `ATMCode`, `location`, `comment`, `status` (default `'O'` Open), `sendip`. Automatically checks plate against stolen vehicles hotlist, syncs to central Gov Webhook, and stores incoming `request_payload` + exact HTTP `201` `response_payload` in `audit_logs`! *(Public / Edge)*
- `GET /api/ai-alerts` or `GET /api/alerts/ai` - **(Public / No Token Required)** Query alerts filtered by `status=O`, `alerttype`, `vehicle_id`, `plate`, with pagination *(Public)*
- `GET /api/ai-alerts/:id` - **(Public / No Token Required)** Single alert details with full base64 frame and decoded public image URL *(Public)*
- `GET /api/ai-alerts/:id/image` - **(Public / Direct Stream)** Serves decoded binary image (JPEG/PNG) with 24-hour cache headers for direct `<img src="...">` rendering in browsers *(Public)*
- `GET /api/ai-alerts/:id/video` - **(Public / Direct Video Stream)** Serves stored alert video clip (`.mp4`) or redirects with HTTP 302 to the vehicle's mounted RTSP camera live stream *(Public)*
- `PUT /api/ai-alerts/:id/acknowledge` - Acknowledge alert (`status='A'`, `acknowledged_by`, `acknowledged_at=NOW()`) *(Public / Officer)*
- `PUT /api/ai-alerts/:id/close` - **(Public / No Token Required)** Close alert with duty officer name and resolution remarks (`status='C'`, `closedBy`, `closedtime=NOW()`) *(Public / Duty Officer)*
- `DELETE /api/ai-alerts/:id` - Remove alert record *(Admin)*

### F3. Police Officer & Patrol Operator Intelligence APIs (`/api/officer/...`) - Scoped for Non-Admin Users
- `GET /api/officer/my-activity` - **(Dedicated Edge In-Vehicle Cockpit API)** Single consolidated edge payload: officer profile, assigned vehicle hardware, 4 mounted RTSP camera streams (FRONT, REAR, LEFT, RIGHT), live GPS telemetry (speed, heading, battery, engine), duty performance metrics (today's alerts on my car, open alerts, acknowledged by me, resolved by me), scoped alerts feed, and personal audit logs *(Officer/User)*
- `GET /api/officer/fleet-activity` - **(City Fleet Grid Situational Awareness)** Consolidated overview of all 6 patrol vans (online status, live GPS pins, speed, battery), all mounted camera feeds, and citywide alert metrics *(Officer/User)*
- `GET /api/officer/dashboard` - Operational intelligence dashboard tailored for field officers: today's alert totals, open count, acknowledged count, hotlist matches, breakdowns by alert type, top urgent alerts, and assigned vehicle telemetry *(Officer/User)*
- `GET /api/officer/alerts` - Scoped, filterable, paginated alert feed (`scope=my|all`, `status`, `alerttype`, `vehicle_id`, `camera_id`, `plate`, `today=1`, `search`, `limit`, `page`). Returns lightweight payload with direct image stream URLs. Use `scope=my` to see my vehicle/actions only, or `scope=all` to see the entire city fleet *(Officer/User)*
- `GET /api/officer/alerts/live` - Lightweight real-time polling endpoint for in-vehicle terminal sirens and notifications (`scope=my|all`, `since_id`, `vehicle_id`). Returns `has_stolen_hit` siren flag *(Officer/User)*
- `GET /api/officer/alerts/:id` - Full single alert inspection with GPS map coordinates, vehicle details, camera details, and stolen watchlist match card *(Officer/User)*
- `GET /api/officer/alerts/:id/image` - Direct binary image stream (JPEG/PNG) decoded from base64 `File_loc` with caching headers for fast rendering without JSON payload bloat *(Public/Officer)*
- `PUT /api/officer/alerts/:id/acknowledge` - Officer acknowledges alert (`status='A'`, sets `acknowledged_by`, `acknowledged_at`, and investigative remark) *(Officer/User)*
- `PUT /api/officer/alerts/:id/resolve` - Officer completes resolution (`status='C'`, sets `action_taken`, `closedBy`, `closedtime`, and action notes) *(Officer/User)*
- `POST /api/officer/alerts/:id/notes` - Officer appends field remarks / witness notes to ongoing alert timeline *(Officer/User)*
- `GET /api/officer/lookup/plate/:plate` - License plate intelligence dossier: instant check against `stolen_vehicles_watchlist` plus all historical sightings in `ai_alerts` with GPS locations and patrol vans *(Officer/User)*
- `GET /api/officer/my-vehicle` - Assigned patrol vehicle profile, live telemetry (speed, heading, GPS, battery), mounted cameras, and today's alert count *(Officer/User)*
- `GET /api/officer/cameras` - Patrol vehicle cameras list with RTSP streams and mount positions *(Officer/User)*
- `POST /api/officer/report-incident` - Field officer manual incident logging with optional photo attachment and automatic plate hotlist check *(Officer/User)*
- Tactical Console: **`officer.html`** or **`/officer`** - Tactical edge console with In-Vehicle Edge Mode vs City Fleet Grid toggle, 4-Camera Edge Matrix, and siren audio alerts.

### G. Exports (Dompdf & PhpSpreadsheet)
- `GET /api/export/pdf/incident/:type/:id` - Printable Police Incident Dossier PDF *(Dompdf)*
- `GET /api/export/excel/events` - Complete multi-sheet AI detection logs Excel `.xlsx` *(PhpSpreadsheet)*
- `GET /api/export/excel/gov-sync` - Official audit report (.xlsx) of all events & alerts synchronized with Central Government API *(PhpSpreadsheet)*

### H. Law Enforcement Email Alerts (PHPMailer)
- `POST /api/alerts/email` - Dispatch critical incident alert to command email *(PHPMailer)*

### I. Dashboard & Compliance Audit
- `GET /api/dashboard/stats` - Live metrics for vehicles, cameras, detections, threats, and system health directly derived from live `ai_alerts` with real-time categorization (`raw_alert_type`, `event_type`, `title`, and priority severity)
- `GET /api/audit-logs` - Police compliance audit trail including `request_payload` and `response_payload` for `ai_alerts` ingestion (`AI_ALERT_INGEST`) and Gov Webhook dispatches *(Admin)*

### J. System Health & Dual-DB Sync Engine
- `GET /api/health` - Live database connection diagnostic, latency, table counts, and environment details
- `GET /api/sync/overview` - Complete relational tables metadata, row counts, indexes, and schema fingerprint *(Admin/User)*
- `POST /api/sync/compare` - Deep schema & row count comparison between current instance and remote server *(Admin/User)*
- `POST /api/sync/export-data` - Export table rows as portable JSON payload *(Admin/User)*
- `POST /api/sync/import-data` - Ingest rows into tables with atomic UPSERT (`ON DUPLICATE KEY UPDATE`) *(Admin)*
- Web Console: **`db_sync.html`** - Dedicated visual synchronization console with side-by-side comparison matrix and terminal log stream.

### K. Government Webhook Upload & Offline Dispatch Engine
Implements integration with Central Government Ingestion Endpoint (`https://api-patrol.urosgeotechlab.com/api/webhooks/receiver`) per `Patrol360_Webhook_API_Integration_Guide.docx`:
- **Canonical Government Event Types**: Standardized into `fire`, `crowd density`, `ANPR`, `smoke`, `face recognition`, `vehicle classification`, `weapon detection`, `BlackListPlate` (stolen/blacklisted vehicle plates), `BlackListFace` (wanted person/suspect watchlist matches), and exact edge alert types like `Stop`, `Start`, `Truck`.
- **Extended Edge Payload Fields (Flat Government Template Spec — matches `crowd.json`, `face.json`, `fire.json`, `plate.json`, `weapon.json` with zero redundant `data`/`eventDetail` nesting)**:
  - `event`: Event lifecycle state (`"log.created"`, `"alert.acknowledged"`, `"alert.closed"`)
  - `eventType`: Canonical event type (`"face"`, `"plate"`, `"weapon"`, `"fire"`, `"crowd"`)
  - `eventId`: Unique integer alert ID (e.g. `5248`)
  - `eventTitle`: Alert title resolved from `alerttype` (extracts sub-title from `<eventType> - <eventTitle>`, e.g. `"Weapon - Gun"` → `"Gun"`, `"Weapon - Knife"` → `"Knife"`; otherwise preserves raw `alerttype` such as `"Start"`, `"BlacklistPerson"`, `"BlacklistPlate-GJ27BS8306"`)
  - `eventLocation`: Human-readable location with coordinates (e.g. `"PoliceStation1 (23.0258, 72.5873)"`)
  - `eventLatitude`: Float latitude (e.g. `23.0258`)
  - `eventLongitude`: Float longitude (e.g. `72.5873`)
  - `vehiclePlateNumber`: Scanned license plate string or null (included on `fire`, `plate`, `weapon` or whenever a plate is attached)
  - `videoClipUrl`: Dedicated MP4 or live RTSP streaming proxy URL
  - `incident_clip`: Incident video clip URL in `/uploads/videos/YYYY/MM/DD/` or stored clip endpoint
  - `vanId`: Exact patrol unit identifier (`vehicle_id`) as received (e.g. `"BMCVAN01"`; falls back to `"Van1"` only when empty)
  - `vanCameraId`: Camera channel integer (`1` to `4`)
  - `vanNumber`: Patrol van registration number (e.g. `"GJ01HW1517"`)
  - `imageUrl`: Full HTTPS URL to the captured evidence frame
  - `bitrate`: Video bitrate (e.g. `"4096 kbps"`)
  - `fps`: Frame rate integer (e.g. `25`)
  - `resolution`: Camera resolution (e.g. `"1920x1080"`)
  - `eventDescription`: Detailed incident description
  - `confidence`: AI model confidence score numeric or null
  - `numberOfPerson`: Detected person/crowd headcount integer or null
  - `comment`: Alert comment / officer remarks from `ai_alerts` (empty string `""` if none)
  - `detectedAt`: ISO/SQL detection timestamp (e.g. `"2026-11-24 18:13:19"`)
  - `actionTaken`: Action taken remarks string
  - `acknowledgedBy`: Officer name or null
  - `acknowledgedAt`: Acknowledgement timestamp or null
  - `closedBy`: Officer name or null
  - `closedTime`: Closure timestamp or null
  - `message`: Complete structured JSON detail string for compliance parsing
  - `createdAt`: ISO/SQL creation timestamp
- **Alert Lifecycle Webhooks**: Automatically dispatches on creation (`log.created`), officer acknowledgment (`alert.acknowledged`), and closure/resolution (`alert.closed` with officer name, closure timestamp, and action taken).
- `GET /api/gov-sync/status` - Live status of government webhook synchronization, queue counts, and endpoint health
- `GET /api/gov-sync/queue` - Paginated inspection of the offline outbox queue (`central_api_dispatch_queue`)
- `GET /api/gov-sync/synced` - JSON list of all events & alerts synchronized with Government API
- `GET /api/gov-sync/export/excel` - Instant, high-speed streaming Excel report (.csv with UTF-8 BOM, opens natively in MS Excel / optional `?format=xlsx`) of all records synced to Government API
- `POST /api/gov-sync/dispatch/:id` - Immediately dispatch a specific `ai_alerts` record to the government portal
- `POST /api/gov-sync/dispatch-batch` - Flush and retry queued/failed offline records in batch *(Store-and-Forward)*
- `POST /api/gov-sync/test-connection` - Ping government receiver to verify `x-api-key` and `x-api-secret` authentication credentials
- `POST /api/webhooks/receiver` - Local webhook receiver implementation compliant with integration guide specs, generating 24-char hex IDs and ISO UTC timestamps

---

## 5. Automated Testing

Run the full PHPUnit test suite:
```bash
cd c:\xampp\htdocs\vehicle_gov\backend
php vendor/bin/phpunit
```

Run the End-to-End REST verification:
```bash
php test_api_endpoints.php
php test_exports.php
```
