# Research: sources/bpf-next/include/trace/events/syscalls.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/syscalls.h`
- Purpose: raw syscall entry/exit tracepoints for architectures that support syscall tracepoints.
- Important symbols/configuration: guarded by `CONFIG_HAVE_SYSCALL_TRACEPOINTS`; `sys_enter` captures syscall ID plus six raw arguments using `syscall_get_arguments()`, and `sys_exit` captures syscall number plus return value. Both are marked with `TRACE_EVENT_FL_CAP_ANY`.
- Dependencies/integration/risk/study notes: depends on arch `pt_regs` and syscall helpers from `<asm/ptrace.h>` / `<asm/syscall.h>`. Integration is intentionally raw and ABI-facing, so arguments are untyped machine values rather than decoded per-syscall fields.
