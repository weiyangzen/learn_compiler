# Research: sources/bpf-next/arch/arm64/kernel/syscall.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/syscall.c`
Purpose: EL0 SVC dispatch path for native and compat syscalls. Important symbols are `do_ni_syscall()`, `invoke_syscall()`, `el0_svc_common()`, `do_el0_svc()`, and `do_el0_svc_compat()`; the common path snapshots `orig_x0`/`syscallno`, handles MTE async-fault restart, applies ptrace/seccomp/syscall-work hooks, uses `array_index_nospec()` for the table lookup, and routes exit tracing/singlestep work. Dependencies include thread flags, context tracking, random kstack offsetting, `sys_call_table`/`compat_sys_call_table`, and the compat fallback in `compat_arm_syscall()`. Risks: `NO_SYSCALL` skip semantics rely on subtle x0 initialization, tracing state can change after entry, and the dispatcher deliberately preserves `BTYPE` across syscall entry/exit.
