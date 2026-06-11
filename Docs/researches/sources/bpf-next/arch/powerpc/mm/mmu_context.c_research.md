# Research: sources/bpf-next/arch/powerpc/mm/mmu_context.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/mmu_context.c`
- Purpose: common `switch_mm_irqs_off()` implementation and small per-arch PGD tracking helpers.
- Important symbols/config: `switch_mm_irqs_off()`, `switch_mm_pgdir()` variants, `arch_exit_mmap()` for non-Book3S64.
- Dependencies/integration: updates `mm_cpumask`, `active_cpus`, membarrier ordering, Altivec stream stop, and dispatches to arch-specific `switch_mmu_context()`.
- Risks: the `smp_mb()` ordering between cpumask publication and TLB/page-table visibility is critical for radix/hash shootdown correctness.
- Study notes: compact but important concurrency file; the long barrier comment is the key design note.
