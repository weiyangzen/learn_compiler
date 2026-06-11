# Research: sources/bpf-next/drivers/misc/cardreader/alcor_pci.c

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/cardreader/alcor_pci.c`
- Purpose: PCI parent/MFD driver for Alcor AU6601/AU6621/AU6625 card-reader controllers, exporting MMIO access helpers and instantiating SD/MS child devices.
- Key symbols: `pci_ids` choose a small `alcor_dev_cfg` (`dma` capability only); `alcor_write*`/`alcor_read*` are exported MMIO helpers; `alcor_pci_probe()` enables PCI, maps BAR0, disables interrupts, sets DMA mask, and calls `mfd_add_devices()` with `alcor_pci_cells`.
- Dependencies/integration: depends on `linux/alcor_pci.h` for IDs/registers/private struct, `MFD_CORE` for child registration, and child drivers named by `DRV_NAME_ALCOR_PCI_SDMMC` / `DRV_NAME_ALCOR_PCI_MS`.
- Risks: global `alcor_pci_cells` are mutated with per-device `platform_data`, which is acceptable in a single-probe sequence but not especially elegant. Resume only re-disables PCIe link states; there is no deeper reinit here.
- Study notes: this is a thin transport/container driver. Most functional behavior is delegated to child MFD devices.
