# Research: sources/bpf-next/mm/mremap.c

Source group: `group-004011-d38a90c8496a`
Grouped report: `Docs/researches/groups/group-004011-d38a90c8496a_research.md`

## `sources/bpf-next/mm/mremap.c`
- Purpose: implementation of `mremap`, including resize-in-place, move-to-new-address, multi-VMA move handling, page-table moves, hugetlb alignment, and userfaultfd interaction.
- Important symbols/config: `struct vma_remap_struct`; `do_mremap()`, `mremap_to()`, `mremap_at()`, `expand_vma()`, `shrink_vma()`, `move_vma()`, `move_page_tables()`, `move_ptes()`. Fast higher-level moves depend on `CONFIG_HAVE_MOVE_PMD/PUD` and THP/PUD support.
- Key dependencies: `mmap_lock`, VMA split/merge helpers, MMU notifiers, rmap locks, pagetable alloc/walk helpers, hugetlb support, KSM, security/accounting, userfaultfd prep/completion.
- Integration role: orchestrates policy validation and then either changes VMA bounds in place or clones/moves VMA metadata plus page tables. It is one of the most integration-heavy VM syscalls because it touches accounting, locking, TLB, notifier, uffd, and rmap concerns together.
- Risks: many recovery paths. `copy_vma_and_data()` can partially move page tables and then revert on error; source/destination VMA invalidation is common after split/merge/unmap; map-count headroom is pre-checked because intermediate splits can temporarily increase VMA count. Multi-VMA move only works for mappings whose placement semantics are safe.
- Study notes: start with `struct vma_remap_struct` and `check_mremap_params()/check_prep_vma()`. Then trace two cases separately: shrink-only and move-with-page-table-copy. `move_page_tables()` is the page-table-focused hot path.
