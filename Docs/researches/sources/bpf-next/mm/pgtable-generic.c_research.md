# Research: sources/bpf-next/mm/pgtable-generic.c

Source group: `group-004015-8134a4f3a0f8`
Grouped report: `Docs/researches/groups/group-004015-8134a4f3a0f8_research.md`

## `sources/bpf-next/mm/pgtable-generic.c`
- Purpose: generic implementations of page-table operations used when an architecture does not override them.
- Important symbols/config: bad-entry scrubbers (`pgd_clear_bad()`, `p4d_clear_bad()`, `pud_clear_bad()`, `pmd_clear_bad()`), generic access/young/clear-flush helpers for PTEs and THP PMDs, THP pgtable deposit/withdraw helpers, `pte_free_defer()`, lockless PTE mapping helpers (`__pte_offset_map()`, `pte_offset_map_*()`), and async kernel pgtable freeing under `CONFIG_ASYNC_KERNEL_PGTABLE_FREE`.
- Dependencies: MMU/TLB APIs, THP configuration (`CONFIG_TRANSPARENT_HUGEPAGE`), RCU, page table lock helpers, and IOMMU invalidation for deferred kernel page-table free.
- Integration role: provides fallback semantics for architecture hooks expected by fault, reclaim, THP, and page-table walking code. `pte_offset_map_lock()` and related functions are core concurrency primitives for stable PTE access.
- Risks/study notes: the lockless mapping helpers depend on precise RCU/interrupt/TLB ordering; the comments around `pte_offset_map_lock()` are essential reading. THP paths have many `#ifndef __HAVE_ARCH_*` fallbacks, so behavior can differ significantly across architectures.
