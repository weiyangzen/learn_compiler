# Research: sources/bpf-next/drivers/dma/sh/Makefile

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/sh/Makefile`
- Purpose: build rules for SuperH/Renesas DMA helper and controller drivers.
- Important symbols/configuration: `shdma-base.o` behind `CONFIG_SH_DMAE_BASE`; composite `shdma.o` from `shdmac.o`; standalone objects for `rcar-dmac`, `usb-dmac`, and `rz-dmac`.
- Dependencies: Kconfig symbols from `drivers/dma/sh/Kconfig`.
- Integration role: organizes shared helper vs controller-specific object generation.
- Risks: none visible.
- Study notes: `shdma-y`/`shdma-objs` pattern indicates `shdma.o` is a multi-object aggregate even though only `shdmac.o` is currently listed here.
