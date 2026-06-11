# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/memory.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/memory.json`
- Purpose: Zen 4 memory-side core PMU table for LS dispatch, store/load forwarding conflicts, DTLB/ITLB behavior, misaligned loads, and TLB flushes.
- Important symbols/config: `ls_dispatch.*`, `ls_stlf`, `ls_l1_d_tlb_miss.*`, `ls_misal_loads.*`, `ls_tlb_flush.all`, `bp_l1_tlb_miss_l2_tlb_*`, and `bp_l1_tlb_fetch_hit.*`.
- Dependencies/integration/risks: `recommended.json` builds TLB metrics from these names while `cache.json` supplies fill-source attribution; page-size-specific counters and `all` counters coexist, so double counting is an easy study mistake.
