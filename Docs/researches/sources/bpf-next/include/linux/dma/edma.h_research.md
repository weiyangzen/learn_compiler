# Research: sources/bpf-next/include/linux/dma/edma.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/edma.h`
Purpose: platform integration API for Synopsys DesignWare eDMA/HDMA. It models register/data/link-list regions, platform-specific callbacks, chip flags, map formats, and probe/remove entry points.

Important symbols: `EDMA_MAX_WR_CH`, `EDMA_MAX_RD_CH`, `struct dw_edma_region`, `struct dw_edma_plat_ops`, `enum dw_edma_map_format`, `enum dw_edma_chip_flags`, `struct dw_edma_chip`, and `dw_edma_probe()/remove()` with config stubs. Dependencies include devices, DMAEngine, IRQ mapping, and address translation callbacks.

Integration role: platform/PCI wrappers describe the eDMA register base, descriptor/data memory regions, IRQ topology, and format quirks, then invoke the common core. Risks: the struct is large and hardware-specific, with multiple arrays that must match channel counts and map format; `cfg_non_ll` also hints that non-linked-list mode affects behavior.

Study notes: the `pci_address` callback and `mf` field are the key clues that this core supports several hardware register/layout variants.
