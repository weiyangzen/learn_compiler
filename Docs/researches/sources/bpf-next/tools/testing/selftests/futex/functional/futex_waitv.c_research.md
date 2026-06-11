# Research: sources/bpf-next/tools/testing/selftests/futex/functional/futex_waitv.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_waitv.c`
Purpose: tests futex2 `waitv` across private/shared waits and several invalid-input cases.

Important symbols/configuration: `NR_FUTEXES 30`; waiter expects wake index `NR_FUTEXES - 1`; shared case uses SysV SHM per waiter; negative tests try missing `FUTEX_32`, unaligned/NULL addresses, and invalid clockid.

Dependencies: `futextest.h`, `futex2test.h`, pthreads, shm APIs, kselftest harness.

Integration role: main multi-wait futex2 syscall coverage.

Risks: several negative tests appear to have inverted result logic: they treat `res == EINVAL` as failure rather than checking `res < 0 && errno == EINVAL`. That weakens trust in those specific assertions.

Study notes: the success-path tests are clearer than the invalid-input tests.
