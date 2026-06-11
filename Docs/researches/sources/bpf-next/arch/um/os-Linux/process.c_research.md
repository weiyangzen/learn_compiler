# Research: sources/bpf-next/arch/um/os-Linux/process.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/process.c`
Purpose: host-side process/memory/signal/futex primitives used by UML. Important symbols: `os_alarm_process()`, `os_kill_process()`, `os_kill_ptraced_process()`, `os_reap_child()`, `os_getpid()`, `os_map/protect/unmap/drop_memory()`, `can_drop_memory()`, `init_new_thread_signals()`, `os_futex_wait/wake()`. Dependencies: raw syscalls, ptrace, `madvise(MADV_REMOVE)`, UML signal setup, and host child processes. Integration role: abstracts host process control and shared-memory operations for both ptrace and seccomp userspace modes. Risks/study notes: `os_getpid()` intentionally bypasses libc caching because clone/TLS semantics matter; `os_kill_ptraced_process()` escalates with ptrace ops after SIGKILL.
