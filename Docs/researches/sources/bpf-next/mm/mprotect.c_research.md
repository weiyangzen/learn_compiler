# Research: sources/bpf-next/mm/mprotect.c

Source group: `group-004011-d38a90c8496a`
Grouped report: `Docs/researches/groups/group-004011-d38a90c8496a_research.md`

## `sources/bpf-next/mm/mprotect.c`
- Purpose: protection-change machinery for `mprotect`, `pkey_mprotect`, and related page-table permission rewrites, including hugepage, uffd-wp, soft-dirty, and NUMA-protection cases.
- Important symbols/config: `change_protection()`, `change_protection_range()`, `change_pte_range()`, `change_present_ptes()`, `mprotect_fixup()`, `do_mprotect_pkey()`. Pkey syscalls are gated by `CONFIG_ARCH_HAS_PKEYS`; NUMA behavior by `CONFIG_NUMA_BALANCING`.
- Key dependencies: `mmu_gather`, MMU notifiers, pagewalk, huge PMD/PUD split/change helpers, `vma_modify_flags()`, `vma_set_page_prot()`, userfaultfd marker support, KSM/perf/security hooks, arch pkey/protection validation.
- Integration role: updates VMA metadata first, then walks page tables to apply matching PTE/PMD/PUD protection changes while issuing notifier invalidations and batched TLB flushes. It bridges VMA flags and actual hardware-visible protections.
- Risks: the writable-upgrade optimization is subtle, especially for anonymous large folios and shared dirty mappings. Marker population/splitting for uffd-wp can force lower-level page tables. Accounting changes around `VM_ACCOUNT` and writable private mappings are easy to break.
- Study notes: separate the problem into two layers: `do_mprotect_pkey()`/`mprotect_fixup()` for VMA semantics, then `change_*_range()` for page-table edits. The batching helpers around large folios are worth reading slowly.
