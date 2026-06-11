# Research: sources/bpf-next/tools/testing/selftests/futex/functional/futex_requeue_pi_mismatched_ops.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_requeue_pi_mismatched_ops.c`
Purpose: ensures the kernel rejects `FUTEX_CMP_REQUEUE_PI` when the waiter slept with plain `FUTEX_WAIT`.

Important symbols/configuration: child blocks on `f1` via `futex_wait`; parent attempts `futex_cmp_requeue_pi` and expects `EINVAL`; if so, it cleans up with `futex_wake`.

Dependencies: `futextest.h`, pthreads, kselftest harness.

Integration role: negative test for waiter/requeue op mismatch detection.

Risks: uses `sleep(1)` to let child enter kernel wait; success/fail messaging has a typo at the end, where the else branch prints “passed” even on failure condition.

Study notes: the core ABI assertion is sound even if the final reporting string is sloppy.
