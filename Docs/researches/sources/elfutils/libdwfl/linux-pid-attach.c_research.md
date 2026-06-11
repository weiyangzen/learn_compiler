# Research: sources/elfutils/libdwfl/linux-pid-attach.c

Source group: `group-004713-abaacb9cd237`
Grouped report: `Docs/researches/groups/group-004713-abaacb9cd237_research.md`

## `sources/elfutils/libdwfl/linux-pid-attach.c`
- Purpose: attach to a live Linux process/thread set, stop threads with ptrace if needed, read memory/registers, and expose them through `Dwfl_Thread_Callbacks`.
- Important symbols/config: `dwfl_linux_proc_attach`, `__libdwfl_ptrace_attach`, `__libdwfl_ptrace_detach`, `pid_memory_read`, `pid_set_initial_registers`, `__libdwfl_get_pid_arg`, `HAVE_PROCESS_VM_READV`.
- Dependencies: Linux `/proc`, `ptrace`, optional `process_vm_readv`, backend register initializer `ebl_set_initial_registers_tid`, internal remote-memory cache types.
- Integration role: runtime state provider for live-process unwinding; reused by other proc-based code through `__libdwfl_pid_arg`.
- Risks/study notes: assumes stop/continue semantics that vary across kernels and works around older-kernel SIGSTOP behavior; memory-reading path is arch-width-sensitive; cached remote memory must be invalidated on detach.
