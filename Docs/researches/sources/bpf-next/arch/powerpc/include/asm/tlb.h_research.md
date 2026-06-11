# Research: sources/bpf-next/arch/powerpc/include/asm/tlb.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/tlb.h`
Purpose: PowerPC-specific TLB shootdown glue on top of `asm-generic/tlb.h`, including page-table invalidation policy and locality helpers. Dependencies/integration: behavior differs for radix vs hash MMU, 32-bit Book3S hash PTEs, and SMP cpumask topology; risk/study note: `tlb_needs_table_invalidate()` and `arch_supports_page_table_move()` are effectively radix feature gates, while `mm_is_core_local()`/`mm_is_thread_local()` shape shootdown optimization scope.
