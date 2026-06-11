# Research: sources/bpf-next/tools/testing/selftests/ptrace/set_syscall_info.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/ptrace/set_syscall_info.c`
- Purpose: exercises `PTRACE_SET_SYSCALL_INFO` by mutating syscall number, arguments, and exit values mid-trace, then confirming both ptrace-visible state and actual tracee results.
- Important symbols: `si[]` table of before/after entry+exit expectations; helpers `check_psi_entry()` and `check_psi_exit()`; `sys_ptrace()`; global `tracee_pid` / `ptrace_stop`.
- Dependencies/integration: depends on `PTRACE_SYSCALL`, `PTRACE_GET_SYSCALL_INFO`, `PTRACE_SET_SYSCALL_INFO`, and raw syscalls in the child. Includes special `kernel_ulong_t` handling for MIPS N32.
- Risks/study notes: one of the stronger ABI tests here; it verifies actual behavioral mutation, not just metadata rewrites.
