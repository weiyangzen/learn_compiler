# Research: sources/bpf-next/arch/microblaze/kernel/signal.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/signal.c`
Signal delivery and return path for MicroBlaze. It defines `rt_sigframe`, copies `sigcontext` to/from userspace, emits a two-instruction `rt_sigreturn` trampoline onto the user stack, flushes caches for that code, and handles syscall restart semantics in `do_notify_resume()`. Integration is with trap return in `entry.S`; risk is high because user-stack code injection, page-table lookup for cache maintenance, and register/PC/r15 conventions must all align.
