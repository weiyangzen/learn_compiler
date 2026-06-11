# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/pipeline.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/pipeline.json`
Defines Goldmont core pipeline/perf events: retired branches and mispredicts, clocks, retire/uop throughput, issue-slot underfill, load blocking, machine clears, and divider activity. Important fields are `EventCode`, `UMask`, `Counter`, fixed-counter aliases (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`), and `PEBS` on branch/load/uop events; it integrates as the main core event catalog for Goldmont, with risks around same-code/many-UMask families, fixed-vs-programmable semantic differences, and PEBS contention noted in descriptions.
