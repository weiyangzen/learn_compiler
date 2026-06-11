# Research: sources/bpf-next/arch/sparc/include/asm/parport_64.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/parport_64.h`
- Purpose: sparc64 ECPP/parport implementation glue, including fake ISA-DMA-style APIs backed by EBUS DMA and an OF platform driver.
- Key symbols/config: DMA-lock shims, `struct sparc_ebus_info`, static DMA-slot state/bitmap, request/free/enable/disable DMA helpers, `ecpp_probe()`, `ecpp_remove()`, OF match table, platform driver, and `parport_pc_find_nonpci_ports()`.
- Dependencies/integration: ties together `parport_pc`, OF/platform devices, `ebus_dma`, and `ns87303` SuperIO config.
- Risks/study notes: this header contains full function definitions and static storage, not just declarations, so it must be included very narrowly. Probe logic branches on parent OF node name `"dma"` and mutates SuperIO config registers directly.
