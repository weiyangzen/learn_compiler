# Research: sources/bpf-next/arch/powerpc/kernel/pmc.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/pmc.c`
- Purpose: minimal PMC/perf interrupt hardware reservation layer plus a POWER4 PMC enable sequence.
- Important symbols/config: `reserve_pmc_hardware()`, `release_pmc_hardware()`, global callback `perf_irq`, fallback handler `dummy_perf()`, `power4_enable_pmcs()` under `CONFIG_PPC_BOOK3S_64`.
- Dependencies: raw spinlock ownership serialization, CPU/perf monitor feature macros, low-level SPR/PMR accessors.
- Integration role: arbitrates exclusive ownership of performance monitor interrupt handling between subsystems and provides a safe disabled default.
- Risks: ownership tracking is by raw caller return address for debugging only; `dummy_perf()` clears different enable bits depending on CPU/config and must remain aligned with PMU exception semantics.
- Study notes: this file is intentionally small; real PMU programming is elsewhere.
