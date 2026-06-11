# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_getfd_test.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_getfd_test.c`
Purpose: validates `pidfd_getfd(2)` for success, permission denial, unknown fd handling, and exit races. Important symbols: fixture `child`, helper child protocol over a socketpair, `sys_kcmp()` comparison of file identity, and tests `disable_ptrace`, `fetch_fd`, `test_unknown_fd`, `no_strange_EBADF`, plus a compile-time skip fallback when the syscall number is unavailable. Dependencies/integration: uses `memfd_create`, `pidfd_open`, `pidfd_getfd`, `kcmp(KCMP_FILE)`, `prctl(PR_SET_PDEATHSIG/PR_SET_DUMPABLE)`, and child<->parent command exchange. Risks/study notes: permission behavior is intentionally tested as a non-root/nobody user, and the last test encodes a specific historical race where `EBADF` was incorrectly returned instead of `ESRCH`.
