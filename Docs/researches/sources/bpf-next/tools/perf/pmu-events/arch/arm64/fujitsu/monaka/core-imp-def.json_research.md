# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/core-imp-def.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/core-imp-def.json`
A tiny Monaka implementation-defined override file that only reintroduces `L1I_CACHE_PRF` with a Monaka-specific description. It depends on the generic architected event name and exists to patch vendor wording into the generated PMU event catalog. Risk is minimal but the file is entirely declarative and only meaningful when combined with the generic ARM event set.
