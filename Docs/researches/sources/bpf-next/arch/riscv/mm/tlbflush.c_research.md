# Research: sources/bpf-next/arch/riscv/mm/tlbflush.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/mm/tlbflush.c`
- Purpose: local and remote TLB invalidation implementation for RISC-V, covering whole-mm, range, page, kernel, hugepage, and deferred-batch flushes.
- Important symbols/config: `has_svinval()` gates use of `SINVAL_VMA` plus `SFENCE_*`; `tlb_flush_all_threshold` switches range flushing to full flush; `__flush_tlb_range()` chooses local flush, SBI remote fence, or IPIs; `flush_tlb_range()` adjusts hugepage stride and handles `SVNAPOT`.
- Dependencies: MM core, SMP/IPI helpers, `mmu_notifier`, SBI rfence support, ASID extraction via `cntx2asid()`, and RISC-V ISA feature detection.
- Integration/risk/study notes: correctness depends on cpumask targeting and ASID choice; range-vs-all threshold is performance-sensitive; hugepage/NAPOT handling is subtle because invalidation granularity must match privileged-arch rules.
