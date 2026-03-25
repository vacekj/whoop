# WHOOP Reverse Engineering Findings

## Scope

This document summarizes the technical findings from investigating WHOOP's web and mobile data surfaces.

Deliberate exclusions:

- No personal identifiers
- No email addresses
- No account or user ids
- No access tokens, refresh tokens, cookies, or secrets
- No raw sensitive payload dumps

Dates referenced below are from work performed on March 25, 2026.

## High-Level Outcome

The WHOOP web app exposes a substantial authenticated API surface for processed and user-facing data.

That web surface appears sufficient for:

- account/profile bootstrap data
- cycle/day summaries
- recovery values
- sleep summaries
- sleep stage timelines
- workout summaries
- high-frequency heart-rate metrics

It is not sufficient for "all raw data."

The Android app stores additional packet-level and binary raw data locally in app databases that are not represented in the web bundle's declared route set.

## Web App Findings

### Web App Version

The web app HTML identified itself as:

- `WHOOP - 5.1.10-535-g63aa0d3c7`

### Auth Model

The web app ships a `WhoopAuth` helper in its shared JavaScript.

Observed auth storage keys:

- `security.accessToken`
- `security.user`
- `whoop-auth-token`
- `whoop-auth-user`
- refresh-related cleanup keys are also referenced

The bundle applies bearer auth to API calls with:

- `Authorization: Bearer <token>`

It also includes a refresh path through:

- `/api-server/oauth/token`

### Web API Base

Observed API base:

- `https://api.prod.whoop.com`

### Declared Web Routes

The web bundle explicitly declared these routes:

- `core-details-bff/v0/cycles/details`
- `activities-service/v1/sports/history`
- `metrics-service/v1/metrics/user/:id`
- `sleep-service/v1/sleep-events`
- `users-service/v2/bootstrap/`
- `/users/:id/preferences`
- `/users-service/v0/users/preference`
- `/api-server/oauth/token`
- `/activities-service/v1/blackouts/current`

Additional direct service-style calls were also present in the bundle for adjacent functionality like avatar upload, billing, invites, and blackouts.

## Verified Web API Behavior

Using a live authenticated session, the following endpoints were confirmed to return useful data.

### Bootstrap

Endpoint:

- `users-service/v2/bootstrap/`

Returned:

- account metadata
- profile metadata
- membership state
- bio data

### Cycle Details

Endpoint:

- `core-details-bff/v0/cycles/details`

Important parameter detail:

- This endpoint expects `startTime` and `endTime`
- ISO timestamps were accepted

Returned structure included:

- cycle object
- sleeps array
- recovery object
- workouts array
- `v2_activities`

Observed fields included:

- cycle timing
- scaled strain
- day strain
- kilojoules
- average heart rate
- max heart rate
- sleep score
- sleep durations by stage
- recovery score
- resting heart rate
- HRV
- respiratory rate
- skin temperature
- SpO2
- workout strain and zone durations

### Sleep Events

Endpoint:

- `sleep-service/v1/sleep-events?activityId=<activity-id>`

Returned:

- stage-level sleep timeline segments

Observed event types included:

- `LATENCY`
- `LIGHT`
- `SWS`
- `REM`
- `WAKE`
- `DISTURBANCES`

### Metrics

Endpoint:

- `metrics-service/v1/metrics/user/:id`

Observed behavior:

- returns time-series data
- verified to return heart-rate samples
- uses `start` and `end`
- accepts ISO timestamps
- enforces a maximum request duration of 168 hours

Implication:

- full history export must be paged in 7-day windows or smaller

### Sports History

Endpoint:

- `activities-service/v1/sports/history`

Returned:

- activity/sport taxonomy metadata

This appears to be catalog data rather than the user's personal activity history.

## Parameter and Wrapper Behavior Seen in the Web Bundle

The web code showed two important wrapper behaviors:

### Standard Range Wrapper

For several endpoints, a wrapper converts:

- `range.start()` -> `start`
- `range.end()` -> `end`

and serializes moments to ISO strings.

### Cycle Details Wrapper

The cycle-details endpoint is specially wrapped so that:

- `start`/`end` become `startTime`/`endTime`

This is why direct requests with `start` and `end` alone failed.

## Browser Session Findings

From the local Brave profile:

- the WHOOP web app user state was present in local storage artifacts
- WHOOP auth cookies were present in the browser cookie store
- the web bundle and browser storage confirmed a live web session model consistent with the authenticated API behavior above

The investigation did not require publishing or storing any live cookie values or tokens in this document.

## Android App Findings

### Emulator Outcome

The WHOOP Android app launched successfully on Android 15 once installed as a full bundle/split package instead of an incomplete base APK.

### App Session Storage

The Android app stores an authenticated session locally, including token material and user/session state.

That session was sufficient to make live authenticated WHOOP API requests.

### Local Databases

The Android app has multiple databases that go beyond the web API surface.

Notable examples:

- `metrics_db`
- `whoop_db`
- `persistent_whoop_db`
- `persistent_packet_db`
- `data_sync_work_db`

### Processed / App Cache Tables

Observed examples in app databases:

- user/profile tables
- recent activities
- GPS tables
- journal answers
- logs

### Raw / Packet-Level Tables

The strongest evidence that app-side data goes beyond the web API was in these packet-oriented tables:

- `table_raw_data`
- `table_console_packets`
- `sensor_data_packets`
- `table_metrics_data`
- `table_research_packets`
- `memfault_packets`
- firmware event packet tables

These store binary `BLOB` payloads and packet metadata.

That is materially different from the web API, which exposes processed application-level resources.

## Web vs App Conclusion

### Web API Is Enough For

- processed day/cycle exports
- recovery exports
- sleep summary exports
- sleep stage timeline exports
- workout summary exports
- high-frequency heart-rate series exports
- profile/bootstrap/account metadata exports

### Web API Is Not Enough For

- low-level strap packet dumps
- binary raw payload exports
- locally cached packet/research stores
- everything the mobile app persists for sensor/firmware/console/raw sync layers

### Practical Conclusion

If the goal is:

- "everything the web app can show plus rich timeseries," the web API is enough

If the goal is:

- "all raw data we can get," then the app-side stores are also required

## Troubleshooting Findings

### MITM / Proxy

The emulator could reach WHOOP through a proxy, but authenticated WHOOP requests failed TLS validation when the proxy was active.

Observed symptoms:

- repeated TLS handshake failures for WHOOP API hosts
- certificate trust errors
- login spinner/retry behavior until the proxy was disabled

Disabling the proxy allowed WHOOP login to succeed.

### Frida

Frida tooling was present locally and could enumerate the emulator, but runtime attach/spawn for a clean live interception workflow still needed more work.

This was not required once direct authenticated API access and local app storage access were available.

## Best Next Steps

1. Use the web API for structured exports:
   - bootstrap
   - cycle details
   - sleep events
   - paged metrics

2. Use app-local databases for packet/raw extraction:
   - `whoop_db`
   - `persistent_packet_db`
   - related packet/raw tables

3. Keep the web and app exports separate:
   - web = processed/user-facing resources
   - app local stores = packet-level/raw artifacts

## Repo Intent

This repo is intended as a sanitized working summary only.

It is safe to share publicly because it omits:

- personal identifiers
- secrets
- live credentials
- direct raw payload dumps
