# Research: sources/bpf-next/arch/um/kernel/ptrace.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/ptrace.c`
Purpose: UML arch ptrace backend for register/user-area access, single-step control, and syscall tracing hooks. Important symbols: `arch_ptrace()`, `user_enable_single_step()`, `user_disable_single_step()`, `syscall_trace_enter()`, `syscall_trace_leave()`, plus fallback to `subarch_ptrace()`. Dependencies: generic ptrace/audit/tracepoint code, `peek_user()/poke_user()/getreg()/putreg()`, thread flags like `TIF_SINGLESTEP` and `TIF_SYSCALL_TRACE*`, and UML register accessors (`UPT_*`). Integration role: bridges generic kernel ptrace with UML task state and emits syscall tracepoints/audit events around syscall dispatch. Risks/study notes: `PTRACE_GETREGS/SETREGS` manually iterate `MAX_REG_OFFSET` with `access_ok()` and `__get_user/__put_user`, so ABI/reg-layout drift is sensitive; unsupported requests deliberately return `-EIO`, which is also the signal to try `subarch_ptrace()`.
