# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_hugetlb_memcg.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_hugetlb_memcg.c`
- Purpose: validates hugetlb accounting against `memory.current` when `memory_hugetlb_accounting` is enabled.
- Important symbols: `get_hugepage_size()` gates the test to 2MB hugepages; `hugetlb_test_program()` allocates a hugetlb mapping, touches pages incrementally, and checks `memory.current` after reserve, first fault, full write, and unmap.
- Dependencies: cgroup v2 memory controller, hugetlb support, `/proc/sys/vm/nr_hugepages`, `MAP_HUGETLB`, and the `memory_hugetlb_accounting` mount option.
- Integration role: targeted controller/accounting regression, not a general hugetlb API test.
- Risks: mutates global `nr_hugepages`; assumes 2MB hugepages and approximate accounting within a 5% tolerance.
- Study notes: the key semantic being tested is “reservation should not charge, actual fault/use should.”
