# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/stall.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/stall.json`
Defines a full architected stall hierarchy for Monaka: frontend/backend, slot-based, memory-bound, cache-level, rename, flow, flush, atomic, and memcpy/set subcauses. It is purely `ArchStdEvent` driven and appears intended as the semantic backbone for topdown-like analysis. Main risk is assuming additivity: the descriptions imply parent/child relationships, but the file does not prove disjoint partitions.
