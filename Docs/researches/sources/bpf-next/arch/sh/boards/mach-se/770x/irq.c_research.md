# Research: sources/bpf-next/arch/sh/boards/mach-se/770x/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/770x/irq.c`
Purpose: IPR-based interrupt-controller registration for multiple SH770x subtypes. Important symbols: `ipr_irq_table[]` differs for SH7705 vs others, `ipr_offsets[]` point at `BCR_ILCR*`, and `init_se_IRQ()` clears all IPRs before `register_ipr_controller()`. Dependencies/integration: machine vector from `setup.c` uses this init path. Risks/study: the IRQ table doubles as documentation for PC-like Super I/O wiring; compile-time CPU subtype changes the whole mapping.
