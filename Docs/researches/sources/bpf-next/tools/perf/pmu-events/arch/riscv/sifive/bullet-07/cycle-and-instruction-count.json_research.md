# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/cycle-and-instruction-count.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/cycle-and-instruction-count.json`
Purpose: minimal Bullet-07 baseline counters for cycles and retired instructions. Key symbols are `CORE_CLOCK_CYCLES` and `INSTRUCTIONS_RETIRED` with distinct raw event codes. Integration role is to provide the denominator counters needed by higher-level analysis against the sibling instruction/memory/microarch tables. Risks/study notes: only two events are present, so users must compose with other files for anything beyond CPI-like baselines.
