# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/pipeline.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/pipeline.json`
- Purpose: Tiger Lake broad pipeline/core execution table: clocks, branch retire/mispredicts, cycle-activity and execution utilization, issue/dispatch/retire flow, machine clears, RS/resource stalls, LSD, and Topdown slot counters.
- Important symbols/config: Core architectural anchors are `INST_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `TOPDOWN.SLOTS`/`TOPDOWN.SLOTS_P`, `UOPS_ISSUED.*`, `UOPS_EXECUTED.*`, `UOPS_RETIRED.*`, `BR_*`, `EXE_ACTIVITY.*`, `RESOURCE_STALLS.*`, and `INT_MISC.*`. Several fixed counters are explicitly named (`Fixed counter 0/1/2/3`), making this file central to metric denominators.
- Dependencies/integration: Depends on the counter inventory from `counter.json` and feeds nearly every higher-level metric family named in `metricgroups.json`. It also complements `frontend.json`, `cache.json`, and `memory.json` by providing denominators and pipeline-state views.
- Risks/study notes: This file mixes architectural events, model-specific events, alias pairs, occupancy counters, thresholded counters, and inverted conditions. Interpretation errors are likely if a consumer ignores `CounterMask`, `Invert`, `EdgeDetect`, or the distinction between per-thread and per-core accounting.
