# Research: sources/bpf-next/arch/mips/kernel/scall32-o32.S

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/scall32-o32.S`
Purpose: 32-bit o32 syscall entry/dispatch path, including stack-argument fetch, tracing/seccomp entry handling, restart bookkeeping, and syscall table definition.

Important symbols/configuration: `handle_sys`, `sys_syscall`, `sys_call_table`, error/illegal/bad-stack paths. Uses `TI_SYSCALL`, `_TIF_WORK_SYSCALL_ENTRY`, `PT_*` saved-register frame fields.

Dependencies/integration: Couples low-level exception entry to C helpers `syscall_trace_enter`, `syscall_exit(_partial)`, seccomp, tracepoints, and the generated `<asm/syscall_table_o32.h>` table.

Risks: User stack argument copying is fault-prone and protected via exception-table entries; syscall restart/error signaling depends on precise `PT_R7/PT_R0/PT_R2` conventions; indirect `syscall(__NR_x)` handling is special-cased.

Study notes: Good reference for classic MIPS syscall ABI mechanics: first 4 args in regs, later args copied from user stack.
