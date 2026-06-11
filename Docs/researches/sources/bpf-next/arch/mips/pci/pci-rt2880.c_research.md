# Research: sources/bpf-next/arch/mips/pci/pci-rt2880.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-rt2880.c`
Purpose: RT288x PCI host platform driver. Key symbols: config address formatter `rt2880_pci_get_cfgaddr()`, config read/write ops, controller/resources, slot-0 helper accessors `rt2880_pci_read_u32/write_u32()`, `rt288x_pci_probe()`, `pcibios_map_irq()`, and `pcibios_plat_dev_init()`. Dependencies: fixed MMIO addresses rather than DT ranges for controller core; generic PCI controller registration. Integration role: maps bridge/I/O regions, programs root complex identity/class/BARs, sets `io_map_base`, and registers the host bridge. Risks/study notes: IRQ mapping `BUG()`s on unknown slots; `pcibios_plat_dev_init()` performs one-time implicit slot-0 setup because firmware/hardware leaves it uninitialized.
