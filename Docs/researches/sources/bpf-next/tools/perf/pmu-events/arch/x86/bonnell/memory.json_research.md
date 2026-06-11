# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/memory.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/memory.json`
- Purpose: Bonnell memory-side events for misalignment/split accesses and software/hardware prefetch activity.
- Important symbols/configuration: `MISALIGN_MEM_REF.*` contains both bubble-cycle and split-access variants, with `.AR` forms for retirement-based counts. `PREFETCH.*` distinguishes hardware prefetch, individual software prefetch opcodes, and grouped L2/software-prefetch classes.
- Dependencies: standard perf parsing; no special PMU unit metadata.
- Integration role: complements cache and pipeline files by exposing alignment penalties and prefetch instruction/request behavior.
- Risks: split/bubble events are subtle and combine alignment and segment-base effects in the descriptions; software-prefetch events mix executed vs retired variants.
- Study notes: if studying latency pathologies on Bonnell, pair these with `cache.json` and `virtual-memory.json`, since this file alone does not show downstream cache/TLB outcomes.
