# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_mr.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_mr.h`
- Purpose: tracepoints for MR page mapping and SGE validation/building.
- Important symbols: `rvt_mr_page_seg`, `rvt_mr_fmr_seg`, `rvt_mr_user_seg`, `rvt_sge_adjacent`, `rvt_sge_new`, `rvt_map_mr_sg`.
- Dependencies: RDMA MR types, `mr.h`, page conversion helpers, and device-name macros.
- Integration role: gives visibility into MR backing layout and SGE construction that underpins send/recv data movement.
- Risks: `virt_to_page(v)` in trace assignment assumes valid virtual mappings for traced addresses; intended for debug, not core logic.
- Study notes: pair with `rvt_lkey_ok()`/MR code elsewhere to see where these tracepoints would fire.
