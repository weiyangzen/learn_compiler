# Research: sources/bpf-next/tools/testing/selftests/mm/hugetlb_fault_after_madv.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb_fault_after_madv.c`
- Purpose: race test for SIGBUS after repeated `MADV_DONTNEED` against a concurrently touched hugetlb page.
- Important symbols/config: one hugetlb page only; `touch()` writes the first byte in a loop while `madv()` repeatedly issues `MADV_DONTNEED`; SIGBUS handler uses `sigsetjmp`/`siglongjmp` to record failure.
- Dependencies: `vm_util.h`, `kselftest.h`, pthreads, hugetlb pool constrained to exactly one page.
- Integration role: concurrency regression reproducer for hugetlb fault-vs-madv interactions.
- Risks: intentionally racy and environment-sensitive; only meaningful when exactly one huge page is available.
- Study notes: the test outcome is “no SIGBUS across many race attempts”, not detailed state inspection.
