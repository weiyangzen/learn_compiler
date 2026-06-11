# Research: sources/bpf-next/drivers/block/rnbd/rnbd-srv-trace.h

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnbd/rnbd-srv-trace.h`
Purpose: tracepoint schema for RNBD server session lifecycle and protocol message processing.

Important symbols/configuration:
- Event class `rnbd_srv_link_class` with concrete `create_sess` and `destroy_sess`.
- Detailed events: `process_rdma`, `process_msg_sess_info`, `process_msg_open`, `process_msg_close`.
- `TRACE_DEFINE_ENUM` and `show_rnbd_access_mode()` for readable access-mode output.

Dependencies:
- Linux tracepoint infrastructure.
- Struct visibility for `rnbd_srv_session`, `rtrs_srv_op`, and protocol message structs.

Integration role:
- Structured observability for session creation/destruction and incoming RNBD requests.

Risks:
- Trace fields depend on message layout and endianness conversions matching protocol ABI.
- `process_rdma` logs raw `flags` from `msg->rw`; interpretation still requires protocol knowledge.

Study notes:
- `process_rdma` captures both transfer payload length (`datalen`) and message body length (`usrlen`), useful for diagnosing zero-data ops like discard/write-zeroes.
- `TRACE_INCLUDE_PATH .` means the header expects local build inclusion layout.
