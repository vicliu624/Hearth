# Changelog

## 0.3.4 — 2026-12-26

### Security

- Update pinned `opentelemetry-api` from 1.45.0 to 1.45.2 (PR #6), addressing unbounded tracestate parsing and quadratic-time traceparent parsing denial of service advisories.
- Update Vite from 8.3.3 to 8.3.7 (PR #7), addressing remote code execution in network-exposed development servers. Rebuild the bundled frontend using the patched toolchain.
- Update `html-react-parser` from 5.2.17 to 6.1.13 and its DOM dependency chain, including `domutils` 4.1.2 (PR #8), addressing nested-feed resource multiplication and quadratic-time DOM traversal.
- Existing Python environments should update using the new `requirements-lock.txt`. Frontend source builds require Node.js 20.19 or newer (or a supported newer Node.js release). No configuration or data migration is required.

## 0.3.3 — 2026-10-21

### Security

- Update pinned `certifi` from 2026.7.22 to 2026.10.19 to remove trust in the affected emSign root certificate (GHSA-6q48-6c7w-9gw2).
- Include the aiohttp and Vite security updates from 0.3.2. Version 0.3.2 was tagged during release preparation; 0.3.3 is the published release containing all three dependency fixes.
- Existing installations should update their Python dependencies using the new `requirements-lock.txt`; Matrix bridge environments also require the updated bridge lock file. No configuration or data migration is required.

## 0.3.2 — 2026-10-21

### Security

- Update the optional Matrix bridge's pinned `aiohttp` dependency from 3.14.3 to 3.14.4 (PR #2), addressing resource exhaustion, initial request/header timeout, and shared-cookie Secure attribute advisories.
- Update Vite from 8.3.1 to 8.3.3 (PR #3), addressing the launch-editor Windows command escaping advisory and development server file access checks. Rebuild the bundled frontend.
- No configuration or data migration is required. Existing Matrix bridge installations must reinstall their optional dependencies using `requirements-matrix-bridge-lock.txt` to receive the aiohttp fix.

## 0.3.1 — 2026-10-19

### Security

- Update the frontend build dependency `source-map-js` from 1.2.1 to 1.2.2 to fix denial of service from malicious indexed source maps (CVE-2026-93749; Dependabot PR #1).
- Rebuild the bundled frontend with the patched dependency. No configuration or data migration is required.

## 0.3.0 — 2026-09-30

### Interactive topology and path exploration

- Add a graph built from observed connections and learned paths. Clicking a node centres it and expands the next level; add graph pagination, back navigation, pan, zoom and connection filtering.
- Preserve distinct accepted TCP connections. Count all paths instead of truncating topology at 300, and replace the first-100 path list with filtering and pagination across the full snapshot.
- Add connection inspection, address copying, related-path browsing and navigation from an address back to its graph connection. Explain graph colours, destination counts and the limits of locally observed topology in Chinese and English.

### Encrypted Matrix ↔ LXMF messaging

- Implement a separate supervised worker for two-way text messaging between an encrypted Matrix room and LXMF users. Support explicit recipient commands, reply routing and help/address commands.
- Persist the LXMF identity, Matrix encryption keys, sync cursor, reply mapping and SQLite message queue. Deduplicate incoming events, reuse transaction IDs for Matrix retries, and retain pending messages across restarts.
- Add bounded retries, recovery of limited Matrix timelines, and retention of encrypted events awaiting keys. Pause forwarding without discarding messages arriving during the pause.
- Show verified worker status, queue counts and the LXMF address in Hearth. Add pause/resume, queued test delivery and retry-failed controls.
- Add the optional `matrix_bridge` dependency extra, pinned bridge dependency constraints, a systemd unit and an operating guide.

### Clear capability reporting

- Configuration state no longer implies that a bridge process is running. Explain that MQTT forwarding is not implemented and Webhook currently supports manual tests only.
- Correct misleading configured/disabled labels and localize bridge descriptions and health-check messages.

### Scope and compatibility

- Matrix/LXMF bridging currently forwards text, up to 8192 UTF-8 bytes per message; attachments are not forwarded. The bridge decrypts and re-encrypts locally and is a trusted endpoint between the two encrypted protocols.
- Existing configuration, identities and data remain compatible. Existing Matrix installations require the separate worker and private credentials; upgrading Hearth alone does not provision a bot or room. See `docs/matrix-lxmf-bridge.md`.
- The graph shows paths known to the local node, not a reconstruction of the entire remote network. It uses no geographic coordinates and does not enable public interface advertisements.

## 0.2.0 — 2026-09-30

### Runtime reliability

- Real backends no longer fall back to simulated peers, paths, or announces when collection fails or returns an empty result. Path snapshots are no longer presented as received announces. Collection failures and unsupported announce/peer observation are explicit.
- Interface operations on managed Reticulum apply the generated configuration, restart the node, and verify the actual interface state. Failed verification restores the previous interface configuration. Other real backends report unsupported control instead of changing an in-memory status.
- Persist the operator's desired node and interface states. Automatic recovery respects intentional stops, including after restarting the management service.
- Initialize the managed transport identity before launching observers, preventing first-start RPC authentication races between the daemon and status utilities.
- Serialize runtime, configuration, and backup operations across CLI and server processes. Check process identity as well as PID; handle Windows virtual-environment launchers and Linux zombie processes.
- Restarting the Web service leaves the managed runtime running. Systemd packaging uses `KillMode=process`; stop the node explicitly before host maintenance when forwarding must also stop.

### Configuration and recovery

- Separate saved drafts from active configuration. Add `GET /api/config/status`, `POST /api/config/apply`, and `hearth config apply`.
- Apply configuration by rebuilding the service graph, validating runtime health, and restoring the previous active configuration on failure. Other running contexts reload the active configuration.
- Role and plugin changes use explicit live-section updates and preserve unrelated pending configuration edits.
- Back up SQLite with its online backup API, including WAL contents. Restore validates archive entries, checksums, configuration, and database integrity before modifying the installation.
- Restore under an exclusive maintenance boundary with rollback on partial write failure. Preserve target-machine deployment paths and include the actual Reticulum transport identity when present.

### Performance

- Serve pages from background observations rather than running `rnstatus` and `rnpath` for each request. Coalesce concurrent cold reads and collect status and paths through a read-only shared-instance RPC observer that cannot start a competing Reticulum instance.
- Remove observation writes from read-only views and avoid rewriting unchanged path and announce snapshots. Add indexes for event and metric history queries.
- Keep failed scheduled jobs alive for subsequent retries. Prevent alerts from recursively generating alerts about their own transitions.
- Compress responses, split frontend vendor bundles, and ship local font subsets with an on-demand full-font fallback.

### Interface and localization

- Rebuild the console with Animal Island UI 2.0.0 and React 19, including data-driven overview, interface, metrics, health, configuration, and sign-in pages.
- Use the library's cards, ribbon titles, patterned backgrounds, controls, tables, tabs, drawers, game-style confirmation dialogs, notifications, progress indicators, image frames, and Naive Icons. Preserve existing management workflows and permission checks.
- Include official scene artwork and Nunito / Noto Sans SC fonts, responsive navigation, appearance preferences, and reduced-motion support.
- Review Chinese and English copy directly against product behavior. Repair 260 corrupted Chinese strings, replace untranslated template text, and share one localization catalog between Python and React.
- Standardize operational terms and distinguish saved configuration from active configuration, observation from online state, and path snapshots from announces. Add catalog, placeholder, and key-reference regression checks.
- Do not infer network failure or emit a topology score when peer observations are unsupported. Keep removed-interface history out of the current topology and exclude failed collections from traffic samples.
- Adapt upstream notification portals for React 19 and localize component-level labels and clock dates.
- Respect role and token permissions in native controls, present browser-friendly authentication errors, and support runtime interface names containing slashes.

### Dependencies and compatibility

- Update FastAPI, Jinja2, Pydantic, SQLAlchemy, Tomli-W, Typer, Uvicorn, HTTPX, and pytest; add psutil and the optional Reticulum 1.5.5 extra.
- The default Linux installer installs the Reticulum extra and uses the real backend for new auto-mode deployments. Explicit mock deployments and existing configuration remain available.
- Add Python dependency constraints and a frontend package lock for reproducible builds.
- Correct traffic counter names to `rx_bytes` / `tx_bytes` and speed fields to `rx_bytes_per_second` / `tx_bytes_per_second`. Prometheus names are now `hearth_interface_rx_bytes_total` / `hearth_interface_tx_bytes_total`. Existing SQLite column names are retained so historical data remains readable.
- Existing installations keep an adjacent `hearth.active.toml` containing the active configuration. Saving alone does not activate changes. Moving deployment paths or changing the listener requires an offline migration.

## 0.1.0

Initial control-plane implementation with runtime supervision, Web/API/CLI management,
configuration revisions, backups, security, and early fleet and extension workflows.
