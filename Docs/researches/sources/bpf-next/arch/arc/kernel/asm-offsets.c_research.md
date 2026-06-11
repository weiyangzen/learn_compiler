# Research: sources/bpf-next/arch/arc/kernel/asm-offsets.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/asm-offsets.c`
`asm-offsets.c` emits structure offsets and sizes into generated assembler constants using `DEFINE()`/`OFFSET()` for `task_struct`, `thread_struct`, `thread_info`, `mm_struct`, and `pt_regs`. It is the ABI bridge between C layout and handwritten assembly in context switch, trap entry, and return code. Config gates add ARCv2-only and accelerator/DSP register offsets. Risk: any C struct layout change without regenerating/consuming these constants correctly will corrupt low-level save/restore paths.
