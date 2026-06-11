# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/pci.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/pci.c`
- Purpose: PCIe transport driver for MT7921/7922/7920/7902, covering device IDs, register remapping, DMA queue topology, probe/remove, suspend/resume, and integration with mt76 bus ops.
- Important symbols: PCI ID table with firmware selection in `driver_data`, `__mt7921_reg_addr()` fixed-map/remap logic, `mt7921_dma_init()`, `mt7921_pci_probe()`, PM ops, and `mt7921_disable_aspm` module parameter.
- Dependencies: PCI core, mt76 MMIO/DMA helpers, chip-specific helpers from `pci_mac.c`/`pci_mcu.c`, and register macros from `regs.h`.
- Integration role: owns the MMIO transport abstraction and queue layout, then hands off to common MT7921 core registration.
- Risks: address mapping is hand-maintained and silently unsupported addresses return `0` after logging; MT7902 has several special cases in queue and IRQ layout; suspend/resume sequencing is long and failure-prone.
- Study notes: `__mt7921_reg_addr()` explains why higher layers can use physical-style addresses while bus ops hit remapped MMIO windows.
