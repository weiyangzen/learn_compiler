# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z10/basic.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z10/basic.json`
Purpose: z10 CPU Measurement Counter Facility base events. Important symbols are `Unit: "CPU-M-CF"` and base `EventName`s for total cycles, instructions, L1I/L1D directory writes, penalty cycles, plus parallel “problem state” variants. Integration is foundational: later s390 metrics and tooling reference these names directly. Risks/study notes: directory writes are effectively cache-miss/source proxies, not generic writes, so they matter semantically in later derived metrics.
