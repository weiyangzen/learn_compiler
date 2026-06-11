# Research: sources/bpf-next/tools/testing/selftests/kcmp/kcmp_test.c

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kcmp/kcmp_test.c`
- Purpose: exercises the `kcmp(2)` syscall for file, files table, VM, FS, signal handler, IO, SysV sem, invalid type, and epoll target comparisons.
- Important symbols: `sys_kcmp()`, `duped_num`, child-side TAP reporting with `ksft_set_plan(3)`, `struct kcmp_epoll_slot`.
- Dependencies/config: raw syscall via `__NR_kcmp`, `linux/kcmp.h`, `epoll`, `pipe`, `fork`, and `kselftest.h`.
- Integration role: ABI sanity test for `kcmp`, including the less common `KCMP_EPOLL_TFD` comparison path.
- Risks: parent does not propagate child result into its own exit path and just returns `0` after `waitpid()`, so harness success depends on child TAP output rather than parent exit semantics. `waitpid(pid2, &status, P_ALL)` uses `P_ALL` as flags, which is unusual/nonzero and worth scrutiny.
- Study notes: the actual assertions all happen in the child; the parent mainly sets up shared state.
