# Research: sources/bpf-next/arch/sparc/include/uapi/asm/ptrace.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/ptrace.h`
Purpose: core ptrace/trapframe/register-window UAPI for SPARC32 and SPARC64. Important symbols: `struct pt_regs`, `pt_regs32`, `reg_window*`, stack-frame layouts, offset macros (`PT_*`, `RW_*`, `SF_*`), and SPARC ptrace request numbers. Integration/risk/study: this is a major binary interface consumed by assembly, ptrace, unwinding, and signal code; offset drift would be catastrophic.
