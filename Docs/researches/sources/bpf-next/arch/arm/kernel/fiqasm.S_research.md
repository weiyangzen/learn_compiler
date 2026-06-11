# Research: sources/bpf-next/arch/arm/kernel/fiqasm.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/fiqasm.S`
Purpose: assembly helpers to save/restore banked FIQ registers. Important symbols/config: `__set_fiq_regs` and `__get_fiq_regs`, switching CPSR to FIQ mode while interrupts stay masked. Dependencies/integration: exported and called from `fiq.c`. Risks/study: compact but privileged-mode sensitive; banked-register assumptions are architecture-specific.
