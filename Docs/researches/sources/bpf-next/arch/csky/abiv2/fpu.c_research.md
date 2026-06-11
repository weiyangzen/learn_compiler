# Research: sources/bpf-next/arch/csky/abiv2/fpu.c

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/fpu.c`
- Purpose: FPU trap/emulation and FPU state save/restore support for ABI v2.
- Key symbols: `fpu_libc_helper()`, `fpu_fpe()`, `save_to_user_fp()`, `restore_from_user_fp()`, large asm blocks for VDSP/FPUv2 vs older layouts.
- Dependencies/integration: uses `pt_regs`, userspace instruction fetch, control/status regs `cr<1,2>` and `cr<2,2>`, optional VDSP support.
- Risks: user instruction decoding is brittle; save/restore path is highly config-specific and must exactly match hardware register file layout.
- Study notes: this file mixes emulation, signal mapping, and context-switch state management.
