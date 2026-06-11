# Research: sources/bpf-next/arch/csky/kernel/signal.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/signal.c`
Implements signal frame setup/restore, `rt_sigreturn`, and user-resume work. It saves/restores `pt_regs` and optional FPU state in `struct rt_sigframe`, routes return through the vDSO `rt_sigreturn`, handles syscall restart cases, and services `_TIF_UPROBE`, pending signals, and resume work in `do_notify_resume`. This is ABI-critical code; risk centers on frame layout stability and restart logic manipulating `pc`/`orig_a0`/syscall number correctly.
