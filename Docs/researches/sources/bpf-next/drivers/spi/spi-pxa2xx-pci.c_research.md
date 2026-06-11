# Research: sources/bpf-next/drivers/spi/spi-pxa2xx-pci.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-pxa2xx-pci.c`
- Purpose: PCI glue for reusing the common PXA2xx SPI core on Intel/CE4100/LPSS/Quark/Merrifield PCI devices.
- Important symbols/configuration: `struct pxa_spi_info` selects a `setup()` routine per PCI ID. Static `dw_dma_slave` instances encode DW DMA request IDs per chipset/port. `pxa2xx_spi_pci_clk_register()` creates a fixed-rate clock for the shared core driver.
- Platform specialization: `lpss_spi_setup()`, `mrfld_spi_setup()`, `qrk_spi_setup()`, and `ce4100_spi_setup()` populate `ssp.type`, `port_id`, chip-select count, DMA params/filter, burst size, and fixed clock rate. LPSS/MRFLD also locate a separate PCI DMA device and bind it into `dw_dma_slave.dma_dev`.
- Probe/remove flow: `pxa2xx_spi_pci_probe()` enables the PCI function, allocates `pxa2xx_spi_controller`, maps BAR0 with `pcim_iomap_region()`, allocates one IRQ vector, and hands off to `pxa2xx_spi_probe()`. Runtime PM autosuspend is configured after core probe. Remove forbids runtime PM and calls `pxa2xx_spi_remove()`.
- Integration role: this file contains no transfer logic; it is strictly bus-specific enumeration and DMA/clock wiring for the reusable core in `spi-pxa2xx.c`.
- Risks/study notes: DMA wiring is chipset-specific and fragile if PCI slot/function assumptions change, e.g. `pci_get_slot(..., PCI_DEVFN(21, 0))` for MRFLD or same-slot DMA device lookup for LPSS. The fixed-rate clock registrations are part of probe correctness because the core driver reads `clk_get_rate()` for speed limits.
