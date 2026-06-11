# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/pipeline.json

Source group: `group-004477-dfe50da62ef8`
Grouped report: `Docs/researches/groups/group-004477-dfe50da62ef8_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/pipeline.json`
- Purpose: Clearwater Forest pipeline/core execution baseline events: retired branches, branch mispredicts, clocks, instructions retired, and topdown slots.
- Important symbols/config: mixes programmable events (`BR_*`, `CPU_CLK_UNHALTED.*_P`, `INST_RETIRED.ANY_P`) with fixed-counter aliases (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`) and dedicated topdown counters (`36`, `37`, `38`). Alias relationships are stated explicitly for `CPU_CLK_UNHALTED.CORE_P`/`THREAD_P` and `TOPDOWN_BE_BOUND.ALL`/`ALL_P`.
- Dependencies/integration: depends on fixed counter numbering and the extended counter inventory from `counter.json`. Topdown events assume perf understands the special fixed topdown slot counters.
- Integration role: this is the central “baseline measurement” file for IPC, branch quality, time normalization, and topdown methodology on Clearwater Forest.
- Risks: alias-heavy naming can confuse users if they assume distinct hardware events. The mix of “Fixed counter N”, numeric counter IDs like `36`, and generic `0..7` means consumers must handle multiple counter classes correctly.
- Study notes: start with `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`, and branch events, then map the topdown entries as slot-accounting views rather than ordinary occurrence counters.
