# Research: sources/bpf-next/drivers/block/rnbd/rnbd-srv.c

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnbd/rnbd-srv.c`
Purpose: RNBD server runtime. It exposes local block devices to RNBD clients over RTRS, enforces access-mode rules, maps RNBD messages to bios, and manages server sessions/device objects.

Important symbols/configuration:
- Module parameters: `port_nr` and `dev_search_path`.
- Global lists/locks: `sess_list`, `dev_list`, `sess_lock`, `dev_lock`.
- Session object model: `rnbd_srv_session`, backing-device object `rnbd_srv_dev`, session-device binding `rnbd_srv_sess_dev`.
- Request handlers: `process_rdma`, `process_msg_open`, `process_msg_close`, `process_msg_sess_info`, dispatch via `rnbd_srv_rdma_ev`.
- Access-mode enforcement: `rnbd_srv_check_update_open_perm()` limits RO/RW/MIGRATION sharing.
- Path resolution: `rnbd_srv_get_full_path()` prepends `dev_search_path` and optionally expands `%SESSNAME%`.
- RTRS integration: `rtrs_srv_open`, `rnbd_srv_link_ev`, `rtrs_srv_resp_rdma`.

Dependencies:
- RTRS server APIs.
- Block layer bio submission and block-device open helpers.
- Protocol/trace/sysfs modules.

Integration role:
- Server-side counterpart to client open/close/io/session-info messages.
- Owns export namespace and authorization semantics.
- Publishes capacity/queue/cache capabilities back in `rnbd_msg_open_rsp`.

Risks:
- Path sanitization only rejects `..`; it does not normalize arbitrary absolute/relative oddities beyond duplicate-slash cleanup in the combined path.
- `keep_id` force-close mode deliberately preserves device ID non-reuse after server-side close because the client may still reference the old ID.
- Session lock and device lock interactions are subtle during open/create sysfs/destroy flows.
- Bio creation uses `bio_alloc(file_bdev(...), !!datalen, ...)`; special zero-data operations then patch `bi_size` manually.

Study notes:
- Existing per-session reopen is idempotent by pathname: `find_srv_sess_dev()` returns the existing binding and the handler only fills a fresh response.
- `dev_search_path` supports multi-tenant export namespaces by substituting `%SESSNAME%`.
- `process_msg_sess_info()` negotiates major protocol version by `min(client, server)`.
- Server replies are sent synchronously through RTRS callback return value handling; non-I/O message handlers return errors via `rtrs_srv_resp_rdma(id, ret)`.
