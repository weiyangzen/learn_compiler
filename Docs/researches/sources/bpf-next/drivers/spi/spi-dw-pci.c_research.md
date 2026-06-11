# Research: sources/bpf-next/drivers/spi/spi-dw-pci.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-dw-pci.c`
- Purpose: PCI transport wrapper for the DW SPI core, handling BAR mapping, IRQ vectors, PCI-specific setup, and per-device descriptors.
- Important symbols: `struct dw_spi_pci_desc` carries `setup`, `num_cs`, `bus_num`, `max_freq`; `dw_spi_pci_mid_init()` derives clock from Medfield clock control MMIO and enables Medfield DMA; `dw_spi_pci_generic_init()` enables generic DMA.
- Dependencies: PCI core APIs, runtime PM, shared DW SPI core and DW DMA helpers.
- Integration role: converts matched PCI IDs into initialized `struct dw_spi` instances and registers them through `dw_spi_add_controller()`.
- Risks: MID clock frequency is derived via direct `ioremap()` of a fixed clock register; wrong bus numbering or descriptor data would miscompute speed. DMA strategy is descriptor-driven per platform.
- Study notes: Elkhart Lake uses static `max_freq = 100000000` and generic DMA; MID parts use legacy clock register scraping plus Medfield DMA filter logic from `spi-dw-dma.c`.
