# Research: sources/bpf-next/tools/testing/selftests/futex/functional/futex_requeue_pi_signal_restart.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_requeue_pi_signal_restart.c`
Purpose: tests signal handling around `futex_wait_requeue_pi`: restart before requeue, `EWOULDBLOCK` after requeue.

Important symbols/configuration: `SIGUSR1` handler logs whether signal came before/after requeue; waiter blocks in `futex_wait_requeue_pi`; main repeatedly signals before successful requeue, then signals after requeue and joins waiter before unlocking PI futex.

Dependencies: `atomic.h`, `futextest.h`, pthread RT scheduling setup, kselftest harness.

Integration role: targets a subtle restart-vs-return semantic corner case in PI requeue.

Risks: timing is intentionally racy and retried until a successful requeue occurs. This is a logic-heavy test with modest direct pass reporting.

Study notes: valuable if studying how the kernel transitions waiters from non-PI to PI state under signal delivery.
