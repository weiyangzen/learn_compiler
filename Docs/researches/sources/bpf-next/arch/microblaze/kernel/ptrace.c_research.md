# Research: sources/bpf-next/arch/microblaze/kernel/ptrace.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/ptrace.c`
Implements MicroBlaze ptrace register access and syscall-tracing hooks. `arch_ptrace()` exposes `PT_*` offsets plus special `PT_TEXT_*`/`PT_DATA_ADDR` pseudo-registers, while `do_syscall_trace_enter/leave()` integrate ptrace, audit, and strict seccomp with syscall entry/exit. Risks: direct writes into saved register images, commented-out cache maintenance for POKEUSR, and reliance on the `pt_regs` layout being complete enough for debugger expectations.
