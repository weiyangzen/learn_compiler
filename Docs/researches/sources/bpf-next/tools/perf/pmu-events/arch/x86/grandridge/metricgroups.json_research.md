# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/metricgroups.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/metricgroups.json`
A pure metadata map from group name to human description for `Flops`, `Ifetch`, `Load_Store_Miss`, power/summary groups, and the TMA hierarchy/helper groups. Its only job is organizing `grr-metrics.json`; the main risk is naming drift, especially because both human-facing groups and helper groups coexist and one key (`load_store_bound`) uses a different naming style.
