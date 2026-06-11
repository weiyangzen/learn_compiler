# Research: sources/bpf-next/tools/testing/selftests/mm/hugetlb_dio.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb_dio.c`
- Purpose: regression test for hugetlb page leaks after O_DIRECT writes that pin a hugetlb user buffer.
- Important symbols/config: `get_dio_alignment()` queries `statx(STATX_DIOALIGN)`; `check_dio_alignment()` skips parameter combinations that would fail before reaching pin/unpin logic; `run_dio_using_hugetlb()` compares free hugepage count before allocation and after `munmap()`.
- Dependencies: `vm_util.h`, `kselftest.h`, `statx`, `O_DIRECT`, hugetlb anonymous mapping, tmpfile-on-`/tmp`.
- Integration role: validates that direct-I/O paths correctly unpin hugetlb-backed user buffers for aligned and offset variants.
- Risks: depends on filesystem DIO support and reported alignment; global free-hugepage accounting can be noisy if the system is busy.
- Study notes: this test is specifically about post-I/O unpin/leak detection, not data correctness.
