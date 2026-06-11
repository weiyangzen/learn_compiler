# Research: sources/bpf-next/tools/testing/selftests/futex/include/futextest.h

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/include/futextest.h`
Purpose: classic futex syscall wrapper library for tests, including fallback op definitions and time64 compatibility logic.

Important symbols/configuration: `futex_t`, `FUTEX_INITIALIZER`; fallback op codes for `WAIT_BITSET`, `WAIT_REQUEUE_PI`, `CMP_REQUEUE_PI`; `SYS_futex` remapping to `SYS_futex_time64` on 32-bit time64 setups; macro `futex(...)` and inline wrappers for wait/wake/bitset/PI/requeue ops and simple atomic helpers.

Dependencies: `linux/futex.h`, raw `syscall()`, libc syscall numbers.

Integration role: foundational user ABI layer for nearly all classic futex tests in the subset.

Risks: macro-based core wrapper relies on overloaded argument meanings; callers must understand each op’s timeout/val semantics. Time64 compatibility is subtle but necessary.

Study notes: if reading any futex test, this header explains almost all syscall invocation patterns.
