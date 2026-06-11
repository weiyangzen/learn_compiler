# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/Makefile

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/Makefile`
- Purpose: build composition for Libertas core and transport modules.
- Important symbols/configuration: `libertas-y` common objects, conditional `mesh.o`, transport objects `usb8xxx`, `libertas_cs`, `libertas_sdio`, `libertas_spi`.
- Integration role: produces one common `libertas.o` plus separate bus-specific modules.
- Risks: note `libertas_cs-objs += if_cs.o` exists here but no `obj-$(...)` line is visible for it in this subset.
