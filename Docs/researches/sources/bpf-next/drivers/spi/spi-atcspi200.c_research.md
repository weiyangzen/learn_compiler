# Research: sources/bpf-next/drivers/spi/spi-atcspi200.c

Source group: `group-003300-3f6fddfd1cdf`
Grouped report: `Docs/researches/groups/group-003300-3f6fddfd1cdf_research.md`

## `sources/bpf-next/drivers/spi/spi-atcspi200.c`
- Purpose: Andes ATCSPI200 memory-oriented SPI controller driver using `spi-mem` ops, regmap-backed register access, polling for small transfers, and DMA for larger aligned transfers.
- Important symbols: `struct atcspi_dev` holds regmap, clock, FIFO sizes, DMA state, and a mutex; `atcspi_prepare_trans()` writes opcode/address/format/control registers for an op; `atcspi_xfer_data_poll()` performs FIFO-based PIO data moves; `atcspi_dma_trans()` maps mem-op data SGs into DMA; `atcspi_exec_mem_op()` serializes execution under `mutex_lock`.
- Configuration details: max transfer size is clamped to `512` bytes per op; DMA threshold is `256` bytes and DMA transfers are rounded down to 4-byte alignment; data merge mode is enabled only for 4-byte-multiple payloads and 8-bit bytes-per-uint assumptions.
- Dependencies/integration: requires MMIO resource mapped through regmap, one enabled clock, optional DMA channels `"rx"`/`"tx"`, and integrates only through `spi_controller_mem_ops` (`exec_op`, `adjust_op_size`). Controller advertises one chip-select and quad RX/TX capability.
- Risks: `TRANS_FMT_DATA_LEN()` is always initialized from `ATCSPI_BITS_PER_UINT`, not per op word size; polling and DMA paths are built around mem-ops only, not generic `transfer_one`; direct casts like `*(unsigned int *)tx_buf` assume alignment when merge mode is active; timeout/error reporting is minimal and mostly informational.
- Study notes: the driver is intentionally narrow: no generic SPI message engine, just memory transactions. The notable patterns are regmap polling, per-op transaction-control composition, and late DMA enable with clean PIO fallback.
