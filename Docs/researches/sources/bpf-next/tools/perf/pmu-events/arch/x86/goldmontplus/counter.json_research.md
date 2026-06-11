# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/counter.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/counter.json`
This is the counter-capability descriptor for Goldmont Plus core PMUs: `Unit: core`, `CountersNumFixed: 3`, `CountersNumGeneric: 4`. It provides the capacity context that the other Goldmont Plus event files assume; there is little logic here, but any mismatch between these limits and per-event `Counter` fields would be an integration risk.
