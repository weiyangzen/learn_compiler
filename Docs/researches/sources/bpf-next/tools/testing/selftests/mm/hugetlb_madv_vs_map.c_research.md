# Research: sources/bpf-next/tools/testing/selftests/mm/hugetlb_madv_vs_map.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb_madv_vs_map.c`
- Purpose: race test ensuring `MADV_DONTNEED` on the sole hugepage does not allow a competing thread to allocate another hugepage spuriously.
- Important symbols/config: three threads perform `madvise`, touch, and extra `mmap(MAP_HUGETLB)` attempts; test loops several times and fails if the extra allocation succeeds.
- Dependencies: `vm_util.h`, `kselftest.h`, pthreads, exactly one free hugepage required.
- Integration role: regression coverage for hugetlb reservation/accounting races between discard and concurrent allocation.
- Risks: intentionally race-dependent; returns `KSFT_PASS/FAIL` directly without full kselftest header/plan framing.
- Study notes: this is a narrow allocator-accounting bug detector, not a general hugetlb functional test.
