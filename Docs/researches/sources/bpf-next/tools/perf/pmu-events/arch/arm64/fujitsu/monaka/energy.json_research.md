# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/energy.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/energy.json`
Defines Monaka energy-related raw events: `EA_CORE`, `EA_L3`, and `EA_LDO_LOSS`. Integration is straightforward vendor PMU exposure for energy accounting, with no dependencies beyond the raw event encodings. The main study note is that the file gives no scaling factor or unit conversion, so consumers need external documentation to turn counts into physical energy.
