# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/instruction.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/instruction.json`
Purpose: Bullet-07 instruction-retirement taxonomy spanning exceptions, integer/FP loads and stores, branches, jumps, arithmetic, and FP subtypes. Important symbols are one-hot-looking power-of-two-ish `EventCode`s and explicit retirement names such as `INTEGER_MULTIPLICATION_RETIRED` and `FP_DIV_SQRT_RETIRED`. Integration role is detailed retired-instruction mix profiling on SiFive hardware. Risks/study notes: the encoding pattern suggests bitfield semantics, but the file does not define whether events are mutually exclusive or composable.
