# Research: sources/bpf-next/arch/sh/kernel/entry-common.S

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/entry-common.S`
- Purpose: main low-level exception, interrupt-return, debug-trap, and syscall dispatch path for SH32; includes `ret_from_exception`, `system_call`, userspace resume/work handling, and `sys_call_table` dispatch.
- Integration: ties together `debug_trap_table`, `do_notify_resume`, `do_syscall_trace_enter/leave`, scheduler/preemption hooks, and the precise `pt_regs` stack layout used by ptrace and signal code. Risk/study: trap-number ABI and saved-register ordering are hard contracts across multiple files.
