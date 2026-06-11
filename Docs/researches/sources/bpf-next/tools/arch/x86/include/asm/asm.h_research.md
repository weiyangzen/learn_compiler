# Research: sources/bpf-next/tools/arch/x86/include/asm/asm.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/asm.h`
- Purpose: x86 assembler/C dual-use macro layer for instruction formatting, pointer-size/register selection, calling-convention register aliases, and exception-table emission.
- Important symbols and deps: `__ASM_FORM*`, `__ASM_SEL`, `_ASM_*` register/instruction aliases, argument-register macros, and under `__KERNEL__`, `_ASM_EXTABLE*`, `_ASM_NOKPROBE`, and `ASM_CALL_CONSTRAINT`.
- Integration/risk/study notes: this is foundational support for inline asm and assembly sources. Many macros change semantics between 32-bit and 64-bit builds, so callers must understand the selected mode.
