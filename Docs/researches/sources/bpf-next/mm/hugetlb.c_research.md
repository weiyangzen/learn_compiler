# Research: sources/bpf-next/mm/hugetlb.c

Source group: `group-004000-3b3fdab236c8`
Grouped report: `Docs/researches/groups/group-004000-3b3fdab236c8_research.md`

## `sources/bpf-next/mm/hugetlb.c`
- Purpose: core HugeTLB implementation for pool management, reservations, VMA/page-table operations, boot-time preallocation, runtime resize/demotion, fault handling, and hugetlbfs integration.
- Important symbols/state: global `hstates[]`, `default_hstate_idx`, `hugetlb_lock`, per-size `struct hstate` counters/lists, `hugetlb_fault_mutex_table`, reservation metadata (`struct resv_map`, `struct file_region`), per-VMA lock helpers, subpool accounting (`struct hugepage_subpool`), and boot-time command-line parsing for `hugepages`, `hugepagesz`, `default_hugepagesz`, `hugepage_alloc_threads`.
- Dependencies: tightly coupled to `hugetlb_vmemmap` optimization/restore, hugetlb cgroup charging, CMA-backed gigantic allocation, mempolicy/cpuset NUMA placement, page migration/hwpoison, mmu notifier/TLB code, and hugetlbfs inode/VMA helpers from other headers.
- Integration role: this is the central control plane. Other files provide policy or helpers, but this file owns the state machine for reserve accounting, folio lifecycle, VMA open/close/split/zap, COW/unshare fault paths, page-cache insertion, PMD sharing/unsharing, and sysfs/sysctl/cgroup init wiring during `hugetlb_init()`.
- Risks: reservation semantics differ for shared vs private mappings and are intentionally inverted for private maps; many paths depend on precise `region_chg`/`region_add`/`region_abort` pairing; lock ordering spans `hugetlb_lock`, per-VMA rwsems, `i_mmap` locks, page-table locks, and fault mutexes; HVO/vmemmap restore failures can turn frees into surplus retention; boot-time gigantic allocation has separate behavior from runtime pages.
- Study notes: follow these clusters separately: `resv_map` range accounting, `alloc_hugetlb_folio()` and `free_huge_folio()`, boot allocation (`hugetlb_bootmem_alloc` / `hugetlb_hstate_alloc_pages*`), fault path (`hugetlb_fault` -> `hugetlb_no_page` / `hugetlb_wp`), and PMD sharing helpers. Those are the dominant invariants.
