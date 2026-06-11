# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/memory.json

Source group: `group-004521-4732a0885e65`
Grouped report: `Docs/researches/groups/group-004521-4732a0885e65_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/memory.json`
- Purpose: Sierra Forest memory-path event catalog centered on retirement-blocking load-head stalls, machine clears from memory ordering, misaligned page splits, and a small set of offcore-response memory-source filters.
- Important symbols/configuration: `LD_HEAD.*_AT_RET` events use one event code with different `UMask` partitions to classify why the oldest retiring load is blocked. `OCR.*` entries again require `MSRIndex`/`MSRValue` programming.
- Dependencies/integration role: this supplements cache-level visibility with retirement-facing memory pressure signals and explicit local/remote DRAM sourcing for demand reads and RFOs.
- Risks: the `LD_HEAD` family is very semantic-heavy; counts are cycles where the head load and retirement are stalled, not raw occurrences of misses or page walks. Offcore filters again depend on correct MSR programming and platform support.
- Study notes: combine this file with `cache.json` for a fuller picture: `cache.json` tells where data came from and how long load classes stalled; `memory.json` tells when the oldest retiring load was the bottleneck and when memory-ordering nukes or split accesses were involved.
