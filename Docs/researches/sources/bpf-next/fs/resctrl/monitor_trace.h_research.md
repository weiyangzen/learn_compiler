# Research: sources/bpf-next/fs/resctrl/monitor_trace.h

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/resctrl/monitor_trace.h`
- Purpose: defines the `trace_resctrl:mon_llc_occupancy_limbo` tracepoint used when checking whether RMIDs can leave limbo.
- Important symbols: single `TRACE_EVENT(mon_llc_occupancy_limbo, ...)` records `ctrl_hw_id`, `mon_hw_id`, `domain_id`, and `llc_occupancy_bytes`.
- Dependencies/config: standard tracepoint machinery via `<linux/tracepoint.h>` and `define_trace.h`; included from `monitor.c` with `CREATE_TRACE_POINTS`.
- Integration role: observability hook for limbo cleanup decisions in `__check_limbo()`, useful for diagnosing RMID recycling and occupancy threshold behavior.
- Risks: no functional risk in this header itself, but trace field naming reflects the CLOSID/RMID distinction and may be important on architectures where RMID depends on CLOSID.
- Study notes: the tracepoint documents the intended public/debug vocabulary better than comments alone: “ctrl_hw_id” for CLOSID-like value and “mon_hw_id” for RMID-like value.
