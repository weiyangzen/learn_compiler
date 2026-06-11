# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_wait.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_wait.c`
Purpose: validate `waitid(P_PIDFD, ...)` on pidfds for normal exit, stop/continue/kill state transitions, and nonblocking pidfds. Important symbols are `ptr_to_u64()`, `__clone_args` with `CLONE_PIDFD`, and the nonblocking `PIDFD_NONBLOCK` cases that distinguish `ECHILD`, `EAGAIN`, and `WNOHANG` behavior. Integration is via `kselftest_harness.h` and `pidfd.h`; a notable risk is kernel-version variance, which is handled by skipping when `pidfd_open()` rejects `PIDFD_NONBLOCK`.
