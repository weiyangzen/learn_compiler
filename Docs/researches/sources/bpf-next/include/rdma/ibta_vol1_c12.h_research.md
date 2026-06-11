# Research: sources/bpf-next/include/rdma/ibta_vol1_c12.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/ibta_vol1_c12.h`
- Purpose: declarative layout for InfiniBand Communication Manager MAD messages from IBTA volume 1, chapter 12.
- Important symbols: `CM_STRUCT` builds packed CM message shell structs with `struct ib_mad_hdr` plus data words; `CM_REQ_*`, `CM_REP_*`, `CM_REJ_*`, `CM_RTU_*`, `CM_DREQ_*`, `CM_DREP_*`, `CM_LAP_*`, `CM_APR_*`, `CM_SIDR_REQ_*`, `CM_SIDR_REP_*` map spec table fields onto `IBA_*` access tuples.
- Dependencies: entirely layered on `rdma/iba.h`; offsets are relative to `sizeof(struct ib_mad_hdr)`.
- Integration role: enables CM code to read/write standardized MAD contents by symbolic field names instead of open-coded offsets.
- Risks: correctness depends on table offsets matching the spec exactly. Because most definitions are macros, misuse produces compile-time-valid but wire-incompatible packets.
- Study notes: this header is best read as a generated spec map. Follow one message type such as `cm_req_msg` end-to-end to see how the tuple macros encode offsets, widths, and types.
