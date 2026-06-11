# Research: sources/bpf-next/drivers/spi/spi-topcliff-pch.c

Source group: `group-003312-7ab29a46300f`
Grouped report: `Docs/researches/groups/group-003312-7ab29a46300f_research.md`

## `sources/bpf-next/drivers/spi/spi-topcliff-pch.c`
- Purpose: PCI-backed SPI master for Intel EG20T / LAPIS ML7xxx PCH/IOH parts, split into a PCI driver that spawns one or more `pch-spi` platform devices and a platform SPI controller driver per channel.
- Important symbols/config: register map (`PCH_SPCR`, `PCH_SPBRR`, `PCH_SPSR`, FIFO/status masks), per-controller state in `struct pch_spi_data`, optional DMA state in `struct pch_spi_dma_ctrl`, global module param `use_dma`, PCI ID table carrying channel count in `driver_data`.
- Transfer path: `pch_spi_transfer()` enqueues `spi_message`s, `pch_spi_process_messages()` runs in workqueue context, selects chip, then uses either PIO (`pch_spi_set_tx()` + IRQ/wait in `pch_spi_set_ir()`) or DMA (`pch_spi_handle_dma()` + `pch_spi_start_transfer()`). IRQ handler services FIFO/finish in PIO mode and overrun/error handling.
- Dependencies/integration: SPI core (`spi_register_controller`), PCI core, shared IRQs, Linux DMAEngine with PCH-specific `pch_dma_slave`, platform bus as an internal layering mechanism, suspend/resume split between PCI-level PM and per-platform-device PM.
- Risks: `pci_iounmap()` is called on `data->io_remap_addr` after it was incremented by channel offset, so unmap uses a shifted pointer; `wait_event_interruptible_timeout(... msecs_to_jiffies(2 * HZ))` mixes jiffy-based and millisecond-based units; DMA SG prep/alloc failure paths are thin and can leak intermediate allocations; `pch_spi_setup_transfer()` sets `SPCR_LSBF_BIT` when `SPI_LSB_FIRST` is *not* set, which deserves hardware-bit verification.
- Study notes: this is an older queue/workqueue style SPI master rather than `transfer_one`; the PCI driver creates per-channel child devices, and most of the interesting behavior is in message splitting, FIFO thresholds, and the PIO/DMA dual path.
