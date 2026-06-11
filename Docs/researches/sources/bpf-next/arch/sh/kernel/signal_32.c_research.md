# Research: sources/bpf-next/arch/sh/kernel/signal_32.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/signal_32.c`
- Purpose: SH32 signal delivery and return paths; builds/restores `sigframe`/`rt_sigframe`, manages FPU state in signal contexts, synthesizes sigreturn trampolines when needed, and handles syscall restart rules.
- Integration: consumes `pt_regs`, FDPIC function descriptors, VDSO sigreturn helpers, and ptrace/single-step state; `do_notify_resume()` is the userspace-return hook. Risk/study: the manual return stub encodings and `UNWINDGUARD` are ABI-relevant details, especially for old compilers/unwinders.
