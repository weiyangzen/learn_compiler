# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/basic.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/basic.json`
- Purpose and symbols: Baseline zEC12 core PMU events, structurally matching z196 basic counters: total cycles/instructions, L1 I/D directory writes and penalty cycles, and problem-state counterparts.
- Dependencies and integration: This provides the minimum `CPU-M-CF` namespace for zEC12 perf support and is the likely dependency base for any transaction or cache metrics on this family.
- Risks and study notes: The near-identity with z196 suggests deliberate cross-generation compatibility for basic counters. Study differences in extended files rather than expecting novelty here.
