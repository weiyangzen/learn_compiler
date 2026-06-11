# Research: sources/bpf-next/arch/arc/kernel/entry-arcv2.S

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/entry-arcv2.S`
This ARCv2-specific low-level entry file defines the vector table, interrupt entry (`handle_interrupt`), several exception handlers, and the ARCv2 return-from-exception logic. It relies heavily on macros from `<asm/entry.h>` and on shared logic included from `entry.S`; notable special cases include soft IRQ bookkeeping, misaligned access handling, page fault redirection, and delay-slot return workarounds. Integration role is first-stage trap/IRQ control flow for HS/ARCv2 cores. Risks are architectural: STATUS/AUX_IRQ_ACT semantics, delay-slot edge cases, and any mismatch with `pt_regs` layout will cause catastrophic control-flow bugs.
