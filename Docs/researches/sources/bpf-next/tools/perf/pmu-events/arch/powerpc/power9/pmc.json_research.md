# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/pmc.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/pmc.json`
Purpose: a POWER9 PMU event table for `perf`, mixing branch, stall, memory-source, tablewalk, frequency, transactional, and FLOP completion counters. Key symbols are `EventCode`, `EventName`, and `BriefDescription`; notable entries distinguish marked vs unmarked loads, local/remote/distant page-table sources, and scalar FLOP widths (`PM_1FLOP_CMPL`, `PM_4FLOP_CMPL`, `PM_8FLOP_CMPL`). Integration is by exact name/code matching with POWER9 PMU support in perf. Risks/study notes: semantics are very architecture-specific and several descriptions encode important caveats such as Radix counting only PTE reloads; this file is clearly a subset rather than a complete taxonomy.
