# Research: sources/bpf-next/drivers/net/ethernet/microchip/fdma/Makefile

Source group: `group-002589-3bb7bf3e4667`
Grouped report: `Docs/researches/groups/group-002589-3bb7bf3e4667_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/fdma/Makefile`
- Purpose: Build wiring for the FDMA helper library.
- Important symbols/config: `obj-$(CONFIG_FDMA) += fdma.o` and `fdma-y += fdma_api.o` build a single composite object from `fdma_api.c` when `CONFIG_FDMA=y`.
- Dependencies: Controlled entirely by `CONFIG_FDMA`.
- Integration role: Makes the FDMA API available as one reusable kernel object for other Microchip Ethernet/switch drivers.
- Risks: Only `fdma_api.o` is included, so any future split helpers must be added here or they will silently not build.
- Study notes: This confirms the subsystem is currently tiny and intentionally library-like.
