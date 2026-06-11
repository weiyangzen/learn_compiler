# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z196/basic.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z196/basic.json`
- Purpose and symbols: Baseline z196 `CPU-M-CF` event table defining core counts for cycles, instructions, L1 I/D directory writes and penalty cycles, plus problem-state variants under event codes 32-37.
- Dependencies and integration: Other z196 metrics or tooling can rely on these canonical names (`CPU_CYCLES`, `INSTRUCTIONS`, `L1I_DIR_WRITES`, `PROBLEM_STATE_INSTRUCTIONS`) as the minimum event vocabulary for this CPU family.
- Risks and study notes: The separation between total and problem-state counters is explicit and useful for privilege-level analysis. The file is small but foundational; any rename would cascade into metric breakage across the family.
