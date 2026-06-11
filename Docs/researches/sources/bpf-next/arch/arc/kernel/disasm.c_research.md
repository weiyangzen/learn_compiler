# Research: sources/bpf-next/arch/arc/kernel/disasm.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/disasm.c`
This is ARC’s instruction decoder for kernel consumers like unaligned-access emulation, kprobes, and kgdb, compiled only when those features are enabled. Core entrypoints are `disasm_instr()`, `get_reg()`, `set_reg()`, and `disasm_next_pc()`, which decode mixed 16/32-bit ARC instructions, branch targets, delay slots, limm operands, and memory access forms. Dependencies are `<asm/disasm.h>`, `pt_regs`, optional `callee_regs`, and configuration for ARCompact vs ARCv2 register layout. Risks: it dereferences raw instruction addresses aggressively, userspace fetch handling is subtle, and any ISA decode bug directly breaks single-step, branch prediction of next PC, and unaligned fixups.
