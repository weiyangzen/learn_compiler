# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/pipeline.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/pipeline.json`
Captures A64FX pipeline-occupancy and cache-pipeline events, starting with architected `STALL_FRONTEND`/`STALL_BACKEND` aliases and then raw EAG/EX/FL/PRX execution-pipe valid counters, predicate-count counters, L1/L1I/L2 pipeline valid/complete counters, and gather/scatter flow events. Dependencies are a mix of `ArchStdEvent` aliases and raw `EventCode`s, so this file bridges generic topdown-style stall names with Fujitsu-specific microarchitectural signals. Study notes: predicate-count events are lane-weighted rather than instruction-counted, and gather/scatter counters are highly implementation-specific, so ratios need care.
