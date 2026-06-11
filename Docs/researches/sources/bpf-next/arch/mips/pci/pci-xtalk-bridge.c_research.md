# Research: sources/bpf-next/arch/mips/pci/pci-xtalk-bridge.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-xtalk-bridge.c`
Purpose: SGI Xtalk-to-PCI bridge host driver with IOC3 emulation, DMA mapping, and hierarchical IRQ domain support. Key symbols: `phys_to_dma()/dma_to_phys()`, IOC3 config emulation helpers, type0/type1 config read/write paths, `bridge_irq_chip` plus domain alloc/activate hooks, many board-specific `bridge_setup_*()` routines, NVMEM-based `bridge_get_partnum()`, and `bridge_probe()/remove()`. Dependencies: SGI bridge ASIC register model, SN IRQ allocation infrastructure, NVMEM one-wire PROM, platform data `xtalk_bridge_platform_data`, and generic PCI root-bus APIs. Integration role: runtime-probes board identity, programs bridge windows/swapping/interrupt routing, scans the root bus, and publishes child devices. Risks/study notes: IOC3 is treated as fundamentally broken and partly emulated; interrupt mapping is cached per slot/pin; board behavior depends on PROM CRC-valid part numbers and exact string matches.
