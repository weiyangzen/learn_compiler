# Research: sources/bpf-next/drivers/spi/spi-fsl-espi.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-fsl-espi.c`
- Purpose: Freescale eSPI master driver using message-level aggregation, FIFO interrupt servicing, optional RX-skip mode, and runtime PM.
- Important symbols: `fsl_espi_check_message()` enforces one speed/BPW across a message; `fsl_espi_check_rxskip_mode()` recognizes write-then-read flash-style messages; `fsl_espi_fill_tx_fifo()` / `fsl_espi_read_rx_fifo()` stream across transfers inside one combined transaction.
- Dependencies: OF resources, runtime PM, Freescale SoC clock query (`fsl_get_sys_freq()`), IRQ-driven FIFO access.
- Integration role: exposes one logical SPI transfer path that can collapse multiple `spi_transfer`s into one hardware transaction via `SPCOM_TRANLEN`.
- Risks: RX-skip mode is constrained to exactly two transfers and the skipped prefix must fit in TX FIFO. Driver rejects mixed BPW/speed within a message and limits total frame length to `SPCOM_TRANLEN_MAX`.
- Study notes: endianness/bit-order handling is explicit via `swab` for LSB-first words wider than 8 bits; message delays are merged by taking the maximum delay across transfers.
