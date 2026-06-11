# Research: sources/bpf-next/drivers/ata/pata_pdc2027x.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_pdc2027x.c`
MMIO libata driver for Promise PDC20268-20277 controllers, with separate UDMA100/133 board profiles and explicit PLL/timing management for 133 MHz mode. Important symbols are the timing tables, MMIO helpers `port_mmio()`/`dev_mmio()`, capability ops (`pdc2027x_cable_detect()`, `pdc2027x_mode_filter()`, `pdc2027x_check_atapi_dma()`), PLL measurement/adjustment (`pdc_detect_pll_input_clock()`, `pdc_adjust_pll()`), and port setup in `pdc2027x_init_one()`. It depends on PCI MMIO BAR 5, libata BMDMA, Promise-specific extended registers, and a whitelist for ATAPI DMA commands; integration is via `module_pci_driver()`. Risks/study notes: controller behavior is sensitive to correct PLL calibration, ATAPI DMA is intentionally restricted, and `pdc2027x_mode_filter()` appears inconsistent with its own comment because it masks UDMA6 when the paired master is not a Maxtor.
