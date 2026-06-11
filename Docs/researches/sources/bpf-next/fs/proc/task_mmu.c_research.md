# Research: sources/bpf-next/fs/proc/task_mmu.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/task_mmu.c`
- Purpose: major MMU task-memory proc implementation: `/proc/<pid>/{maps,smaps,smaps_rollup,numa_maps,clear_refs,pagemap}` plus helpers for `status/statm` style memory accounting.
- Important symbols/config: `task_mem()`, `task_vsize()`, `task_statm()`, VMA iteration machinery (`m_start/m_next/m_stop`), `proc_pid_maps_operations`, smaps walkers, `do_procmap_query()`/`PROCMAP_QUERY` ioctl, `clear_refs_write()`, `pagemap_read()`, `PAGEMAP_SCAN` ioctl. Feature coverage depends on `CONFIG_NUMA`, `CONFIG_PER_VMA_LOCK`, `CONFIG_PROC_PAGE_MONITOR`, THP/HUGETLB/userfaultfd configs.
- Dependencies/integration: deeply coupled to MM walkers, folios, soft-dirty, uffd-wp, build IDs, mmu notifiers, VMA naming, hugetlb, shmem, and procfs task access helpers from `internal.h`.
- Risks/study notes: this is the densest ABI surface in the set. Many user-visible bit layouts and ioctl structs are encoded here; locking strategy changes between per-VMA lock and `mmap_lock` fallback are critical for correctness and scalability.
