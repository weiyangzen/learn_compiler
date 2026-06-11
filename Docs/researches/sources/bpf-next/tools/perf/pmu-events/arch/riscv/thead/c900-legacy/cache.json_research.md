# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/cache.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/cache.json`
Purpose: legacy T-Head C900 cache/TLB event definitions. Important symbols use zero-padded hex strings and cover L1 I/D accesses and misses, I/D/JTLB misses, and last-level cache read/write access/miss pairs. Integration is perf PMU event naming for an older vendor schema. Risks/study notes: “legacy” and names like `JTLB_MISS` signal nonstandard terminology; readers should be careful not to map these directly onto newer T-Head PMU models.
