# Research: sources/bpf-next/arch/m68k/amiga/cia.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/amiga/cia.c`
- Purpose: interrupt support for the two Amiga CIA chips and their sub-IRQs.
- Important symbols: `ciaa_base`, `ciab_base`, `cia_set_irq()`, `cia_able_irq()`, shared `cia_handler()`, `cia_irq_chip`, `auto_irq_chip`, and `cia_init_IRQ()`.
- Dependencies: CIA register layout, Amiga custom interrupt request bits, generic IRQ APIs, and IRQ numbering from `asm/amigaints.h`.
- Integration role: each CIA sits behind an autovector level; this code turns autovector IRQ2/6 into chains of CIA subinterrupts and exposes them as Linux IRQ lines.
- Risks/study notes: register accesses are serialized only by local IRQ disable inside the main handler, not by explicit spinlocks. Correct behavior depends on preserving cached `icr_mask`/`icr_data` shadow state alongside hardware ICR semantics.
