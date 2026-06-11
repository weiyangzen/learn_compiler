# Research: sources/bpf-next/drivers/block/rnbd/rnbd-proto.h

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnbd/rnbd-proto.h`
Purpose: on-wire RNBD protocol and block-op translation helpers shared by client and server.

Important symbols/configuration:
- Protocol version constants: `RNBD_PROTO_VER_MAJOR 2`, `MINOR 2`.
- Default transport port: `RTRS_PORT 1234`.
- Message ABI structs: `rnbd_msg_hdr`, `rnbd_msg_sess_info(_rsp)`, `rnbd_msg_open`, `rnbd_msg_close`, `rnbd_msg_open_rsp`, `rnbd_msg_io`.
- Access control enum: `RNBD_ACCESS_RO/RW/MIGRATION` plus `rnbd_access_modes[]`.
- I/O flag encoding: op in low 8 bits, modifiers above via `RNBD_F_*`.
- Translators: `rnbd_to_bio_flags()` and `rq_to_rnbd_flags()`.

Dependencies:
- Kernel block request flag definitions and endian types.
- Used by both client/server runtime and server tracepoints.

Integration role:
- Defines the stable ABI validated by `BUILD_BUG_ON()` in client/server init.
- Encodes how Linux block operations are projected onto RNBD transport messages.

Risks:
- `rq_to_rnbd_flags()` sets `RNBD_F_FUA` when `op_is_flush(rq->cmd_flags)` is true; the naming suggests FUA, but the condition is based on flush semantics, so this is worth checking carefully during protocol review.
- `rnbd_access_modes[]` is `static const` in a header, so each translation unit gets its own copy.
- ABI sizes are fixed and padding/reserved fields are explicitly part of compatibility.

Study notes:
- `rnbd_msg_open_rsp` carries device geometry and capability limits used to configure the local queue.
- `max_hw_sectors` and `max_segments` exist in the response, but client code uses session-level queried limits for some queue settings rather than all response fields.
