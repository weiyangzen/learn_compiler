# Research: sources/bpf-next/tools/testing/selftests/mm/thuge-gen.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/thuge-gen.c`
Purpose: selftest for selecting different huge page sizes via `mmap(MAP_HUGETLB)` and `shmget(SHM_HUGETLB)`. Key routines are `find_pagesizes()` scanning `/sys/kernel/mm/hugepages`, `read_free()`/`show()` for free-page accounting, and `test_mmap()` / `test_shmget()` that verify hugepage consumption by comparing free counts before and after touching mappings. Dependencies are `vm_util.h`, `kselftest.h`, hugetlb sysfs, `shm*` APIs, and root/shmmax provisioning; x86-64 additionally expects 1G hugepage support for full coverage. Study notes: the test is capacity/selection oriented rather than content-oriented, and it intentionally skips if shmmax or reserved hugepages are insufficient.
