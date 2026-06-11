# Research: sources/bpf-next/drivers/media/platform/microchip/Makefile

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/microchip/Makefile`
Build composition for the Microchip platform subtree. `microchip-isc-common.o` aggregates `microchip-isc-base.o`, `microchip-isc-clk.o`, and `microchip-isc-scaler.o`; `microchip-isc.o` and `microchip-xisc.o` are single-object product drivers for SAMA5D2 and SAMA7G5 respectively. `obj-$(CONFIG_...)` ties Kconfig symbols to actual objects, including standalone `microchip-csi2dc.o`. Integration role: shared ISC code is compiled once and linked into both ISC variants through the `VIDEO_MICROCHIP_ISC_BASE` symbol. Study note: symbol export/import relationships in `microchip-isc-base.c` and `microchip-isc.h` are necessary because the product drivers are separate modules/objects.
