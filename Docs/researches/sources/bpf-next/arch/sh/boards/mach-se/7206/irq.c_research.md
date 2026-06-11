# Research: sources/bpf-next/arch/sh/boards/mach-se/7206/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7206/irq.c`
Purpose: custom IRQ chip for the SE7206 FPGA interrupt groups. Important symbols: hard-coded `INTSTS*`, `INTMSK*`, `INTSEL`, `IRQ*_IRQ` values, per-IRQ `enable/disable/eoi` functions that manipulate both CPU IPR and FPGA masks/status, and `make_se7206_irq()` that installs `handle_level_irq`. Dependencies/integration: machine vector uses `init_se7206_IRQ()`. Risks/study: three Linux IRQs each cover grouped FPGA sources, so mask/status bit layouts are central and non-obvious.
