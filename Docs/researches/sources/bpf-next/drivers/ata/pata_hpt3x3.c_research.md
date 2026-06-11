# Research: sources/bpf-next/drivers/ata/pata_hpt3x3.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_hpt3x3.c`
Driver for HPT343/363-era controllers with simple PCI-config timing programming and optional DMA support compiled under `CONFIG_PATA_HPT3X3_DMA`.

- Important symbols: `hpt3x3_set_piomode()` and `hpt3x3_set_dmamode()` write mode numbers into config dwords `0x44` and `0x48`; timing model is simple mode-index encoding rather than large lookup tables.
- DMA path: conditional helpers `hpt3x3_freeze()`, `hpt3x3_bmdma_setup()`, and `hpt3x3_atapi_dma()` implement workarounds for hangs, stale DMA status bits, and outright reject ATAPI DMA.
- Probe/init: `hpt3x3_init_chipset()` resets register `0x80` and varies PCI latency depending on `PCI_COMMAND_MEMORY`; `hpt3x3_init_one()` maps only BAR4, derives taskfile/ctl offsets from that single region, and activates via `ata_bmdma_interrupt`.
- Integration role: uses hand-built `ata_host_alloc_pinfo()`/`pcim_iomap_regions()` plumbing instead of `ata_pci_bmdma_init_one()` because all taskfile access is forced through BAR4 to dodge hardware errata.
- Risks/study notes: DMA support is build-time optional and marked “Further debug needed”; `probe` does chipset setup before `pcim_enable_device()`, which is unusual but consistent with legacy assumptions in this file.
