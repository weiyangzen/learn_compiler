# Research: sources/bpf-next/arch/x86/include/asm/ptrace.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/ptrace.h`
- Defines x86 `struct pt_regs` for 32-bit and 64-bit/FRED, plus helpers for mode detection, register access, syscall-gap detection, kernel-stack reads, and kernel argument extraction.
- Depends on segment constants, `asm/proto.h`, and paravirt state; used by ptrace, signal handling, tracing, exception entry, kprobes/ftrace. High-risk details: struct layout is entry-ABI-sensitive, FRED overlays (`fred_cs`, `fred_ss`) change semantics of CS/SS slots, and helpers like `regs_get_kernel_stack_nth()` rely on fault-safe reads.
