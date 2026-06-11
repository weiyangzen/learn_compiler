# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_cq.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_cq.h`
- Purpose: tracepoint definitions for CQ creation and CQ entry/poll events.
- Important symbols: `rvt_create_cq`, `rvt_cq_enter`, `rvt_cq_poll`; event classes capture CQ mmap status, vector selection, WC fields, and immediate data.
- Dependencies: RDMA CQ/WC structs and `RDI_DEV_ENTRY` helpers.
- Integration role: instruments CQ lifecycle and completion traffic used by QP/SRQ/MR paths.
- Risks: decoding depends on WC opcode stability; printed user-CQ state is pointer-based (`ip` presence) rather than semantic.
- Study notes: useful when following completion generation from `rvt_cq_enter()` callers.
