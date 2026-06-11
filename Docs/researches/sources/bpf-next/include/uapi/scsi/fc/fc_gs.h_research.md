# Research: sources/bpf-next/include/uapi/scsi/fc/fc_gs.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/scsi/fc/fc_gs.h`
- Purpose: UAPI for Fibre Channel Common Transport (`CT`) used by FC services such as directory/name service, management, time, and alias services.
- Important symbols/config: `struct fc_ct_hdr` fixed at `FC_CT_HDR_LEN`; service-type enum `fc_ct_fs_type`; command/response codes `FC_FS_RJT` / `FC_FS_ACC`; reject reason/explanation enums `fc_ct_reason` and `fc_ct_explan`.
- Dependencies: only `<linux/types.h>`.
- Integration role: common prefix for service-layer requests/responses; headers like `fc_ns.h` define subtype-specific payloads expected to follow this CT header.
- Risks: explanation enum is explicitly incomplete; consumers should preserve unknown reason/explanation values. `ct_mr_size` is dual-purpose (“maximum / residual size”), so semantics depend on request/response direction.
- Study notes: pair this with `fc_ns.h`: `fc_gs.h` gives the transport envelope, `fc_ns.h` gives the directory-service body.
