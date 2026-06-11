# Research: sources/bpf-next/tools/testing/selftests/futex/functional/futex_wait_timeout.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_wait_timeout.c`
Purpose: timeout semantics coverage for classic futex wait, wait bitset, requeue PI, lock PI, and futex2 `waitv`.

Important symbols/configuration: `timeout_ns` default 100 µs; `futex_get_abs_timeout()` builds absolute times; `get_pi_lock()` holds a PI lock forever to force timeout; `test_timeout()` normalizes expected error checking.

Dependencies: `futextest.h`, `futex2test.h`, pthreads, kselftest harness.

Integration role: validates per-op clock and timeout ABI behavior, including the special realtime-only interpretation of `FUTEX_LOCK_PI`.

Risks: tests rely on very small timeouts, so noisy environments may be marginal. The `lock_pi` invalid-flag case expects `ENOSYS`, reflecting kernel ABI quirks rather than intuitive `EINVAL`.

Study notes: the comments around `FUTEX_LOCK_PI` realtime semantics are particularly useful.
