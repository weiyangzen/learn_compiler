# Research: sources/bpf-next/include/trace/events/vmscan.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/vmscan.h`
- Purpose: large reclaim/vmscan tracepoint set covering kswapd, direct reclaim, slab shrinkers, LRU isolation/shrinking, writeback under reclaim, throttling, and hopeless-kswapd state.
- Important symbols/config: helper flag printers `show_reclaim_flags` and `show_throttle_flags`; `TRACE_DEFINE_ENUM` exposes `KSWAPD_CLEAR_HOPELESS_*`; direct-reclaim begin/end event classes are reused across memcg variants under `CONFIG_MEMCG`.
- Dependencies/integration: depends on MM, memcg, shrinker, GFP flag printers, reclaim stats, and LRU naming macros; this is one of the main observability contracts for memory pressure behavior.
- Risks/study notes: several events print `__entry->ent.pid` and IRQ context flags, so understanding generated trace-entry layout matters; `classzone` naming is intentionally preserved for ABI compatibility even though the field is `highest_zoneidx`.
