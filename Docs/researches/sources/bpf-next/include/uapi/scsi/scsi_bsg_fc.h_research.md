# Research: sources/bpf-next/include/uapi/scsi/scsi_bsg_fc.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/scsi/scsi_bsg_fc.h`
- Purpose: BSG/`sg_io_v4` UAPI for Fibre Channel transport management and passthrough, covering host-class and remote-port-class ELS/CT/vendor requests.
- Important symbols/config: message-code masks `FC_BSG_CLS_MASK`, `FC_BSG_HST_MASK`, `FC_BSG_RPT_MASK`; specific opcodes like `FC_BSG_HST_ELS_NOLOGIN`, `FC_BSG_HST_CT`, `FC_BSG_RPT_ELS`; request union in `struct fc_bsg_request`; common reply union in `struct fc_bsg_reply`; status codes in `fc_bsg_ctels_reply`.
- Dependencies: only `<linux/types.h>`, but comments assume `sg_io_v4` usage and mention `scsi_netlink.h` formatting rules for vendor IDs.
- Integration role: bridge between generic SCSI BSG transport and FC-specific control-plane operations without requiring a normal block I/O path. Lets userspace issue raw-ish ELS/CT operations via host or existing rport context.
- Risks: message payloads encode FC address IDs as 3-byte big-endian arrays, not host integers. `FC_DEFAULT_BSG_TIMEOUT` uses `HZ` although this header only includes `linux/types.h`; userspace consumers may not get that macro. Result interpretation is split between `result` and per-message reply payload.
- Study notes: the most important distinction is host-addressed vs rport-addressed commands. For ELS/CT replies, comments explicitly document two reject-reporting modes; callers must inspect both `status` and returned payload contents.
