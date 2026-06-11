# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/general.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/general.json`
This mixed catalog combines standard timing events with V3-specific CHI completer-busy counters. Important symbols are `CPU_CYCLES`, `CNT_CYCLES`, and custom events `L2_CHI_CBUSY0` through `L2_CHI_CBUSY3` plus `L2_CHI_CBUSY_MT`, which use explicit `EventCode`s `0x198`–`0x19C`. It integrates as a base timing/general-purpose set and as fabric-pressure observability for L2 CHI responses; the main risks are that the custom CHI events are V3-specific and that `CPU_CYCLES` versus `CNT_CYCLES` represent different clocks, which matters for normalization.
