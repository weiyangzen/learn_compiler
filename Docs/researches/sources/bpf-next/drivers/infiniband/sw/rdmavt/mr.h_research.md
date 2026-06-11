# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/mr.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mr.h`
Purpose: `rdmavt` MR type wrapper and MR-related function prototypes.

Important symbols: `struct rvt_mr`, `to_imr()`, and the exported MR operations.

Dependencies/integration: wraps `struct rvt_mregion` from `rdma_vt.h` and is used by the MR implementation and callers.

Risks/study notes: `struct rvt_mregion mr` must be last, which is a layout constraint worth preserving.
