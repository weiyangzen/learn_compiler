# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/memory.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/memory.json`
Architectural memory-access and alignment-latency catalog with an errata tag on `LD_RETIRED` (`AC03_CPU_52`). It backs cache/TLB/utilization metrics; visible risk is that even a seemingly foundational retired-load counter is flagged as unreliable on this core.
