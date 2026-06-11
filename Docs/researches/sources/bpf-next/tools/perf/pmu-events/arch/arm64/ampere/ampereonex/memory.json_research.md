# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/memory.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/memory.json`
Memory event list for AmpereOneX, slimmer than AmpereOne and adding custom `BPU_FLUSH_MEM_FAULT`. The main visible risk is again errata on `LD_RETIRED` (`AC04_CPU_21`), which affects any load-retirement-based study.
