# Research: sources/bpf-next/tools/testing/selftests/nolibc/nolibc-test.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/nolibc/nolibc-test.c`
Purpose: monolithic nolibc selftest binary that exercises startup state, syscall wrappers, libc-compatible stdlib/stdio behavior, formatting/parsing, memory allocation, and stack protector behavior across `nolibc`, glibc, and musl-like builds. Important symbols: `EXPECT_*` assertion macros and helpers, `run_startup` / `run_syscall` / `run_stdlib` / `run_printf` / `run_protection`, constructor probes, `prepare()` for PID 1 environments, and `test_names[]` plus `main()` range parser (`argv[1]` or `NOLIBC_TEST`). Dependencies/integration: relies on many kernel ABIs (`openat2` not here, but extensive syscalls, `/proc`, `/dev`, timerfd, namespaces, ptrace, reboot`), `nolibc-test-linkage.h`, libc feature macros, and direct kernel behavior differences guarded by `is_nolibc` / `is_glibc`. Risks/study notes: test numbering is line-number based, so edits can silently renumber cases; many checks are environment-sensitive (`/proc`, privileges, page size, filesystem support, PID 1 mode), and some expectations deliberately diverge by libc implementation.
