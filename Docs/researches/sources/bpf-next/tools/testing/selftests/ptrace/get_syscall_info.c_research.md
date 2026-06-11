# Research: sources/bpf-next/tools/testing/selftests/ptrace/get_syscall_info.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/ptrace/get_syscall_info.c`
- Purpose: verifies kernel `PTRACE_GET_SYSCALL_INFO` entry/exit semantics against a fixed syscall sequence.
- Important symbols: `args[][7]` expected syscall nr/args, `exit_param[]` expected results, `sys_ptrace()`, and stop-loop keyed by `ptrace_stop`.
- Dependencies/integration: `PTRACE_TRACEME`, `PTRACE_SETOPTIONS(PTRACE_O_TRACESYSGOOD)`, `PTRACE_SYSCALL`, and `struct ptrace_syscall_info`.
- Risks/study notes: architecture-agnostic only insofar as the chosen syscalls and ABI fields match expectations; size checks on returned structures make this an ABI contract test, not just semantic validation.
