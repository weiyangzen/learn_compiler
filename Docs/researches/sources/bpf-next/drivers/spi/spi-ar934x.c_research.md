# Research: sources/bpf-next/drivers/spi/spi-ar934x.c

Source group: `group-003300-3f6fddfd1cdf`
Grouped report: `Docs/researches/groups/group-003300-3f6fddfd1cdf_research.md`

## `sources/bpf-next/drivers/spi/spi-ar934x.c`
- Purpose: SPI controller driver for Qualcomm Atheros AR934x/QCA95xx, built around a simple per-message programmed-I/O loop and hardware shift engine.
- Important symbols: `struct ar934x_spi` stores controller, base, clock, and cached clock rate; `ar934x_spi_clk_div()` computes register divider; `ar934x_spi_setup()` clamps supported speed range; `ar934x_spi_transfer_one_message()` serializes each transfer chunk into `DATAOUT`, triggers `SHIFT_CTRL`, polls completion, and optionally reads `DATAIN`.
- Configuration details: supported BPW mask is only 8/16/24/32; controller advertises `SPI_LSB_FIRST` only; each inner transfer sends up to `bpw` bytes packed into a 32-bit register, with `term` set on the final chunk of the final transfer.
- Dependencies/integration: uses platform MMIO resource plus enabled clock, DT compatible `qca,ar934x-spi`, and SPI core `transfer_one_message`; delays are integrated via `spi_delay_exec()` and `spi_transfer_delay_exec()`.
- Risks: `bpw` is computed as `bits_per_word >> 3` only for 8..31, otherwise forced to 4, so odd widths above 8 are treated coarsely; no interrupt/DMA path, only `readl_poll_timeout(..., 5)`; transfer status errors collapse to `-EIO` without richer diagnosis.
- Study notes: this is a compact controller driver that relies on hardware chip-select shifting (`AR934X_SPI_SHIFT_CS(n)`) and message-level synchronous execution rather than finer-grained transfer scheduling.
