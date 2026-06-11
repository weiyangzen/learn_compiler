# Research: sources/bpf-next/mm/pagewalk.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/pagewalk.c`
- **Purpose:** Generic page-table walking framework for user VMAs, kernel mappings, address_space mappings, and a single-address folio lookup helper.
- **Important symbols/config:** Recursive walkers `walk_pgd_range()` down to `walk_pte_range_inner()` drive callbacks from `struct mm_walk_ops`; public entry points include `walk_page_range()`, `walk_kernel_page_table_range()`, `walk_page_range_debug()`, `walk_page_mapping()`, and `folio_walk_start()`; `check_ops_safe()` forbids `install_pte` through the safe/exported interfaces.
- **Dependencies:** Uses VMA iteration, page-table allocation helpers (`__p4d_alloc`, `__pud_alloc`, `__pmd_alloc`, `__pte_alloc`), hugetlb walkers, huge-page split helpers, per-VMA locking support, and kernel TLB/cache update helpers.
- **Integration role:** This is common MM infrastructure reused by many subsystems that need structured traversal over page tables while abstracting level folding, hugetlb vs normal VMAs, and optional hole callbacks.
- **Risks:** Locking requirements vary by API and are strict; debug/no-VMA walkers can observe unusual entries without PTL protection; `folio_walk_start()` returns with PTL held and only guarantees short-term stability until the matching end helper is called.
- **Study notes:** Two important separations are visible: "safe" public walkers vs internal `*_unsafe()` walkers that may install PTEs, and VMA-backed walks vs `no_vma` debug/kernel walks that must handle missing intermediate tables differently.
