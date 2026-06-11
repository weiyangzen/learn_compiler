# Research: sources/bpf-next/drivers/spi/spi-xtensa-xtfpga.c

Source group: `group-003312-7ab29a46300f`
Grouped report: `Docs/researches/groups/group-003312-7ab29a46300f_research.md`

## `sources/bpf-next/drivers/spi/spi-xtensa-xtfpga.c`
- Purpose: minimal Xtensa FPGA SPI host built on `spi_bitbang`, write-only, with a tiny MMIO interface (`START`, `BUSY`, `DATA`) that shifts data out in 16-bit chunks.
- Important symbols/config: `struct xtfpga_spi`, `xtfpga_spi_txrx_word()` as the only active word-transfer callback, `SPI_CONTROLLER_NO_RX`, supported BPW range `1..16`, `BUSY_WAIT_US` polling budget.
- Integration role: platform driver with OF match `"cdns,xtfpga-spi"`, no explicit clock or IRQ management, only `SPI_MODE_0` word callback installed.
- Risks: partial words are accumulated in `xspi->data` and only flushed when `data_sz >= 16`; `chipselect()` merely resets `data_sz`, so a transfer ending with less than 16 pending bits appears to drop those bits; busy-wait timeout only warns via `WARN_ON_ONCE` and does not surface an I/O error.
- Study notes: this driver is intentionally tiny and transmit-only; it is useful mostly as a reference for how `spi_bitbang` can front extremely simple FPGA soft-IP, but its framing/flush behavior deserves close review.
