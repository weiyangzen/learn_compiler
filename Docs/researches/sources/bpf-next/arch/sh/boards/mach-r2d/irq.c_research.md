# Research: sources/bpf-next/arch/sh/boards/mach-r2d/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-r2d/irq.c`
Purpose: interrupt-controller setup for both R2D-1 and R2D-PLUS revisions, with runtime selection via FPGA version register. Important symbols: duplicated `vectors_*`, `mask_registers_*`, and `irl2irq_*` tables, shared `rts7751r2d_irq_demux()`, and `init_rts7751r2d_IRQ()` which inspects `PA_VERREG & 0xf0`. Dependencies/integration: machine vector uses both `mv_init_irq` and `mv_irq_demux`. Risks/study: board detection tolerates “manual says 0x00, reality 0x30” for R2D-1, which is useful hardware lore.
