# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/pipeline.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/pipeline.json`
This is the main Grand Ridge core-event catalog: branch retire/mispredict families, clock/instruction aliases, load-blocks, machine clears, misc-retired events, serialization, full topdown FE/BE/bad-spec/retiring families, and retired uop subtypes. It is the backbone for `grr-metrics.json` and shares names with other architectures while changing taxonomy (`NEAR_CALL`, `INDIRECT`, `THREAD` aliases, explicit topdown slot events), so the main risks are alias/deprecation churn, same-code/different-UMask ambiguity, and misinterpreting these slot-based counters without the accompanying metric formulas.
