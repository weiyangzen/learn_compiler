# Research: sources/binutils-gdb/gdb/testsuite/lib/my-syscalls.S

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/lib/my-syscalls.S`
Purpose: hand-written Linux syscall wrappers with stable syscall instruction labels for debugger tests. Important symbols/config: arch-specific `SYSCALL` macro, labels `my_execve`, `my_execve_syscall`, `my_exit`, `my_exit_syscall`, support for x86_64/i386/aarch64/loongarch64. Dependencies/role: wraps raw syscalls so tests can break exactly on the syscall instruction. Risks/study notes: comments are explicit that only up to 3 args and non-returning syscalls are supported; ABI assumptions are architecture-specific.
