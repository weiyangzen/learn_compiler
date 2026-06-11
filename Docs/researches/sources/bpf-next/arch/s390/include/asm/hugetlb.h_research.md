# Research: sources/bpf-next/arch/s390/include/asm/hugetlb.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/hugetlb.h`
s390 hugepage arch ops: hugepage support is gated by `cpu_has_edat1()`, with explicit hooks for set/get/clear of huge PTEs and inline wrappers for access-flag updates, write-protect, and flush/clear behavior. Notably, userfaultfd write-protect helpers are stubs (`mkuffd_wp`, `clear_uffd_wp`, `uffd_wp` all no-op/0), and `huge_pte_clear()` chooses empty region3 vs segment entry based on entry type. Integration is with generic hugetlb and s390 page-table formats; risk centers on mixed PMD/PUD huge mappings and the deliberately absent UFFD-WP semantics.
