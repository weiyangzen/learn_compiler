# Research: sources/bpf-next/tools/testing/selftests/futex/functional/futex_requeue.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_requeue.c`
Purpose: basic futex requeue behavior tests without PI.

Important symbols/configuration: global `f1`; `waiterfn()` waits with timeout; `requeue_single` requeues one waiter then wakes on `f2`; `requeue_multiple` creates 10 waiters, wakes 3 during requeue, then wakes the remaining 7 from `f2`.

Dependencies: `futextest.h`, pthreads, kselftest harness.

Integration role: simple correctness coverage for `FUTEX_CMP_REQUEUE` and subsequent wake counts.

Risks: threads are not joined, so tests assume wakeup/exit is sufficient before process teardown. Sleep-based synchronization (`usleep(WAKE_WAIT_US)`) is coarse.

Study notes: small but good reference for expected `futex_cmp_requeue` return values.
