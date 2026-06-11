# Research: sources/bpf-next/arch/m68k/include/uapi/asm/ptrace.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/uapi/asm/ptrace.h`
Purpose: userspace ptrace register layout and request numbers. Key symbols: `PT_*` indices, `struct pt_regs`, `struct switch_stack`, `PTRACE_*` requests. Integration/risk/study: exact layout is consumed by ptrace, signal frames, and debuggers; note ColdFire-specific bitfield ordering inside `pt_regs`.
