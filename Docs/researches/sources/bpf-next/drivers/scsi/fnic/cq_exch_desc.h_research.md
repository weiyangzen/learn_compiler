# Research: sources/bpf-next/drivers/scsi/fnic/cq_exch_desc.h

Source group: `group-003202-2dd4e697b37f`
Grouped report: `Docs/researches/groups/group-003202-2dd4e697b37f_research.md`

## `sources/bpf-next/drivers/scsi/fnic/cq_exch_desc.h`
Declares completion descriptors for exchange/FCP-specific queues plus decode helpers for exchange status, FCP receive completions, and SGL completions.

- Purpose: supports non-Ethernet FNIC completion formats used by FCoE exchange handling.
- Important symbols: `struct cq_exch_wq_desc`, `struct cq_fcp_rq_desc`, `struct cq_sgl_desc`; enums `cq_exch_status_types` and `cq_sgl_err_types`; masks such as `CQ_FCP_RQ_DESC_*` and `CQ_SGL_*`.
- Decode helpers: `cq_exch_wq_desc_dec()`, `cq_fcp_rq_desc_dec()`, `cq_sgl_desc_dec()` unpack completion bits, sequence markers, VLAN stripping, FC CRC/FCoE error bits, and SGL error state.
- Dependencies: `cq_desc.h` and the assumption that these structs are layout-compatible enough to cast to `struct cq_desc` for common fields.
- Integration role: feeds exchange completion status into upper FNIC/FCP logic, especially target/initiator data handling and SGL fault reporting.
- Risks: no endian conversion is used here for most scalar fields, unlike `cq_enet_desc.h`; that suggests hardware/native-endian assumptions and is worth checking if this code is ever reused on different endian architectures.
- Study notes: `cq_sgl_desc_dec()` explicitly “cheats” by treating `exchange_id` as the CQ completed index, so callers must understand that this is semantic reuse, not a generic CQ decode.
