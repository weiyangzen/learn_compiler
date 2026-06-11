# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/exception.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/exception.json`
Provides T410’s architected exception surface, including standard local exception types and extra `EXC_TRAP_*` classes for exceptions not taken locally. Its role is richer exception/trap observability than the simpler Monaka exception file. Risk is low; the long descriptions are helpful but there are no custom raw subevents to disambiguate further.
