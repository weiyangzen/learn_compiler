# Research: sources/bpf-next/drivers/spi/spi-tegra114.c

Source group: `group-003311-a6c1c1525a31`
Grouped report: `Docs/researches/groups/group-003311-a6c1c1525a31_research.md`

## `sources/bpf-next/drivers/spi/spi-tegra114.c`
- Purpose: NVIDIA Tegra114/124/210 SPI master driver with mixed PIO/DMA transfer engine, GPIO or hardware CS handling, per-device clock tap delays, and runtime PM.
- Important symbols: `struct tegra_spi_data` is the main state carrier: DMA channels/buffers, transfer cursors, cached command/timing registers, PM/reset resources, and current transfer metadata. High-level orchestration lives in `tegra_spi_transfer_one_message()`.
- Configuration details: transfer setup is split across `tegra_spi_setup_transfer_one()`, `tegra_spi_start_transfer_one()`, and helpers that choose packed vs unpacked mode, FIFO vs DMA, and dual vs single lane. `tegra_spi_set_hw_cs_timing()` maps `spi_delay` values into Tegra CS timing registers.
- Dependencies/integration: uses `spi_controller.transfer_one_message`, `setup`, `cleanup`, `set_cs_timing`, threaded IRQs, two coherent DMA buffers, named DMA channels `rx`/`tx`, reset control, runtime PM, and DT match data for SoC quirks (`has_intr_mask_reg`).
- Risks: the state machine is complex and split between hard IRQ, threaded IRQ, DMA callbacks, and message loop; timeout/error paths reset the controller and invalidate cached CS state. Packed/unpacked conversions are sensitive to `bits_per_word` and residual byte counts.
- Study notes: this is a strong reference for a full-featured Linux SPI master: per-transfer reconfiguration, DMA fallback thresholds, message-level CS policy, and robust recovery logic.
