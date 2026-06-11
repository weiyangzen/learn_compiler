# Research: sources/bpf-next/drivers/spi/spi-pci1xxxx.c

Source group: `group-003307-7df4d193bf6a`
Grouped report: `Docs/researches/groups/group-003307-7df4d193bf6a_research.md`

## `sources/bpf-next/drivers/spi/spi-pci1xxxx.c`
- Purpose: Microchip PCI1xxxx SPI bus driver for one or two hardware SPI instances, with optional BAR2-backed DMA and MSI fan-out.
- Important symbols/config: `struct pci1xxxx_spi`, per-instance `struct pci1xxxx_spi_internal`, the large PCI/DMA register map, `pci1xxxx_spi_transfer_with_io()`, `pci1xxxx_spi_transfer_with_dma()`, `pci1xxxx_spi_dma_init()`, and suspend/resume config save via `store_restore_config()`.
- Dependencies/integration: PCI core, MSI/MSI-X vector allocation, SPI core `transfer_one`/`set_cs`/`can_dma`, DMA-mapped scatterlists, and a hardware syslock protecting shared system registers.
- Risks: DMA is only enabled on newer revisions (`dev_rev >= 0xC0`) and only when mapped to PF0; otherwise the driver silently falls back to PIO. DMA path requires TX SG data and does not support pure RX DMA. Probe allocates each controller with `devm_spi_alloc_host(dev, sizeof(struct spi_controller))` and then stores per-instance state separately with `spi_controller_set_devdata()`, which is unusual and worth double-checking. Suspend waits in a polling loop for in-flight transfers to finish.
- Study notes: the interrupt model splits into SPI completion plus DMA RD/WR completion vectors. The DMA flow is staged: DMA-to-command-buffer completion triggers GO, SPI completion schedules DMA-from-response-buffer and next SG chunk.
