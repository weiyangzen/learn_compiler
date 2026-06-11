# Research: sources/bpf-next/kernel/entry/syscall-common.c

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/entry/syscall-common.c`
- Purpose: out-of-line syscall tracepoint wrappers to avoid duplicating tracepoint code in architecture syscall entry/exit paths.
- Important symbols/config: `trace_syscall_enter()` calls `trace_sys_enter()` then rereads the syscall number; `trace_syscall_exit()` emits `trace_sys_exit()`.
- Dependencies/integration: depends on `trace/events/syscalls.h` and the generic syscall number accessor `syscall_get_nr(current, regs)`.
- Risks/study notes: reread-after-trace is intentional because probes/BPF attached to the tracepoint may rewrite the syscall number.
