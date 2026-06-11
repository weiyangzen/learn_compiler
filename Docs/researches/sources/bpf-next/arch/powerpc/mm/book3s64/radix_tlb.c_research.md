# Research: sources/bpf-next/arch/powerpc/mm/book3s64/radix_tlb.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/radix_tlb.c`
- Purpose: radix-specific TLB/PWC invalidation for process, partition, kernel, range, hugepage, and guest/LPID scopes on POWER9+.
- Important symbols/config: low-level asm wrappers `__tlbiel_*`/`__tlbie_*`, selection helpers `_tlbiel_pid()`, `_tlbie_va()`, `flush_type_needed()`, exported APIs like `radix__flush_tlb_mm()`, `radix__flush_tlb_range()`, `radix__flush_tlb_kernel_range()`, `radix__flush_all_lpid()`. Tunables: `tlb_single_page_flush_ceiling`, `tlb_local_single_page_flush_ceiling` via `debugfs`.
- Dependencies/integration: tied to `mm->context.id`, `mm_cpumask`, `active_cpus`, coprocessor refcounting, pseries `H_RPT_INVALIDATE`, and CPU errata/feature bits (`CPU_FTR_ARCH_31`, P9 TLBIE bugs, GTSE availability). Called by page-table updates, mm teardown, THP collapse, and KVM/HV guest invalidation paths.
- Risks: correctness depends on subtle escalation rules between local `tlbiel`, global `tlbie`, hypervisor invalidation, and extra PWC flushes. The lazy-TLB cpumask trimming logic is concurrency-heavy and easy to regress.
- Study notes: read the file in layers: asm encodings, bug-fixup helpers, local/global multicast wrappers, then policy (`flush_type_needed()`). That separation explains why many exported flush APIs are thin wrappers.
