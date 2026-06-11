# Research: sources/bpf-next/drivers/ata/pata_pdc202xx_old.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_pdc202xx_old.c`
Driver for older Promise 2024x/20262-20267 controllers using PCI config-space timing registers and special DMA/clock switching. Key logic includes `pdc202xx_configure_piomode()`, `pdc202xx_set_dmamode()`, `pdc2026x_bmdma_start()/stop()` for 33/66 MHz switching and ATAPI/LBA48 assist registers, plus `pdc202xx_irq_check()` using a Promise-specific status register. It depends on libata BMDMA, Promise BAR layout, and PCI config programming; integration selects one of three `ata_port_info` profiles based on PCI ID. Risks/study notes: timing registers are shared and can be disturbed by DMA setup, ATAPI DMA is explicitly disabled on newer variants, and `pdc2026x_dev_config()` clamps `max_sectors` to 256 due hardware state-machine limits.
