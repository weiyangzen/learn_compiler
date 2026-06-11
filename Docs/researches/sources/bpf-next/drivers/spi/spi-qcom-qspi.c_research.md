# Research: sources/bpf-next/drivers/spi/spi-qcom-qspi.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-qcom-qspi.c`
- Purpose: Qualcomm QSPI controller driver for SPI memory-style half-duplex transfers, with PIO and controller-native DMA descriptor chains, OPP-based clock scaling, interconnect bandwidth voting, and runtime PM.
- Important symbols/configuration: `struct qspi_cmd_desc` is the hardware DMA descriptor format; `struct qspi_xfer` captures the active half-duplex direction/buswidth/buffer; `struct qcom_qspi` holds MMIO, clock bulk array, DMA descriptor pool, ICC path, speed cache, and IRQ lock. `host->mem_ops` only customizes `adjust_op_size`; normal `transfer_one` drives actual transfers.
- PIO path: `qcom_qspi_pio_xfer_cfg()/ctrl()` program direction, fragment bit, and buswidth-derived IO mode; IRQ side uses `pio_read()` and `pio_write()` to drain/fill FIFOs and finalizes when `rem_bytes` hits zero.
- DMA path: enabled only if transfers arrive with mapped SGs. `qcom_qspi_setup_dma_desc()` validates SG count, 32-byte alignment, and read sizes being multiples of 4, allocates a linked list of `qspi_cmd_desc` objects from a DMA pool, and starts the chain by writing `NEXT_DMA_DESC_ADDR`. IRQ frees descriptors on `DMA_CHAIN_DONE`.
- Performance/power integration: `qcom_qspi_set_speed()` drives OPP rate to `speed_hz * 4` and votes matching CPU-to-QSPI interconnect bandwidth. Runtime resume re-enables ICC, clocks, and restores the last OPP-derived rate.
- Risks/study notes: the controller is explicitly half duplex and favors SPI-mem style access patterns. DMA has strong alignment/size constraints and silently falls back to PIO with `-EAGAIN`. `prepare_message()` programs chip select, mode, and delays once per message, while `transfer_one()` only changes the per-transfer direction/buffer details.
