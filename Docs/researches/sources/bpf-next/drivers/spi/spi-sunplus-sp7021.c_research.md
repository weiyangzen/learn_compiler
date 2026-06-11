# Research: sources/bpf-next/drivers/spi/spi-sunplus-sp7021.c

Source group: `group-003311-a6c1c1525a31`
Grouped report: `Docs/researches/groups/group-003311-a6c1c1525a31_research.md`

## `sources/bpf-next/drivers/spi/spi-sunplus-sp7021.c`
- Purpose: Sunplus SP7021 SPI controller driver supporting both host and target (`spi-slave`) modes from one platform driver.
- Important symbols: `struct sp7021_spi_ctlr` holds separate master/slave register windows, IRQs, completions, mode, and active TX/RX state. Host path is interrupt/FIFO driven (`sp7021_spi_host_transfer_one()` + `sp7021_spi_host_irq()`); target path is DMA-address based and half-duplex (`sp7021_spi_target_tx()` / `sp7021_spi_target_rx()`).
- Configuration details: `prepare_message` precomputes CPOL/CPHA/LSB/CS polarity into `xfer_conf`; `sp7021_spi_setup_clk()` derives a simple divider from the controller clock. Host transfers are chunked into `SP7021_SPI_DATA_SIZE` (255-byte) pieces with a 16-byte FIFO window.
- Dependencies/integration: uses `devm_spi_alloc_host()` or `devm_spi_alloc_target()`, runtime PM, reset/clock APIs, two named MMIO resources (`master`, `slave`), and two named IRQs (`master_risc`, `slave_risc`). Target mode manually maps transfer buffers with `dma_map_single()`.
- Risks: target mode only accepts pure TX or pure RX transfers and rejects full-duplex. Host transfer code assumes both `tx_buf` and `rx_buf` are valid when advancing chunk pointers, which is consistent with `SPI_CONTROLLER_MUST_RX | SPI_CONTROLLER_MUST_TX` but worth remembering. System resume calls `clk_prepare_enable()` without a visible matching disable in system suspend.
- Study notes: useful contrast between SPI host and SPI target integration in the kernel; the split master/slave register blocks are explicit in the driver design.
