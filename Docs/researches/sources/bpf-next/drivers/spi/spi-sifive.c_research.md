# Research: sources/bpf-next/drivers/spi/spi-sifive.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-sifive.c`
- Purpose: SPI host-mode driver for SiFive controllers, using MMIO registers, optional DT tuning, and either polling or interrupt-completion for FIFO-sized bursts.
- Important symbols: `struct sifive_spi` tracks `regs`, `clk`, `fifo_depth`, `cs_inactive`, and `done`; `sifive_spi_prepare_message()` programs CS polarity/device selection and clock mode; `sifive_spi_prep_transfer()` sets `SCKDIV` and `FMT`; `sifive_spi_transfer_one()` pushes up to `fifo_depth` bytes per batch.
- Dependencies/config: relies on Linux SPI core callbacks (`prepare_message`, `set_cs`, `transfer_one`), DT properties `sifive,fifo-depth` and `sifive,max-bits-per-word`, clock API, IRQs, and OF match `sifive,spi0`.
- Integration role: exposes a generic SPI controller with single/dual/quad support flags, 8-bit-only transfers, GPIO chip-select handling, and suspend/resume via `spi_controller_suspend/resume`.
- Risks/study notes: transfer logic treats `t->len` as byte/word count and only supports 8-bit frames despite some format register generality; RX watermark is reprogrammed per burst but TX watermark remains fixed; CS-line auto-probe depends on writable/readable `CSDEF` behavior and may be platform-fragile.
