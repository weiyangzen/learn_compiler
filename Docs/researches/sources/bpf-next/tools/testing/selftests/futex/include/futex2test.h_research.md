# Research: sources/bpf-next/tools/testing/selftests/futex/include/futex2test.h

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/include/futex2test.h`
Purpose: futex2 syscall numbers, struct fallback, flags, and helper wrappers.

Important symbols/configuration: fallback `__NR_futex_waitv`, `__NR_futex_wake`, `__NR_futex_wait`; defines `struct futex_waitv` if absent; provides `futex_waitv()`, `futex2_wait()`, `futex2_wake()` wrappers; defines `struct futex32_numa`.

Dependencies: `linux/time_types.h`, `stdint.h`, `syscall()`, classic futex flags from included headers.

Integration role: adapter layer for newer futex2 tests independent of libc support.

Risks: `futex_waitv()` dereferences `timo` unconditionally when building `__kernel_timespec`, so callers must pass non-NULL in this visible implementation.

Study notes: pairs with `futextest.h`; classic and futex2 helpers coexist in the suite.
