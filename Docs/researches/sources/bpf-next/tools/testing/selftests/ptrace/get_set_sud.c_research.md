# Research: sources/bpf-next/tools/testing/selftests/ptrace/get_set_sud.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/ptrace/get_set_sud.c`
- Purpose: harness test for ptrace get/set of syscall user dispatch configuration.
- Important symbols: raw `sys_ptrace()`, `struct ptrace_sud_config`, child `PTRACE_TRACEME` + `SIGSTOP`, parent tests `PTRACE_GET_SYSCALL_USER_DISPATCH_CONFIG` defaults then `PTRACE_SET_*` and readback.
- Dependencies/integration: depends on `linux/ptrace.h`, `PR_SYS_DISPATCH_*` constants, and `kselftest_harness.h`.
- Risks/study notes: only validates a simple config round-trip, not runtime dispatch behavior.
