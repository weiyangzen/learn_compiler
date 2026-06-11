# Research: sources/bpf-next/drivers/spi/spi-jcore.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-jcore.c`
- Purpose: simple polling SPI controller driver for J-Core.
- Important symbols/config: `struct jcore_spi` caches CS bits, speed divisor bits, requested speed, and reference clock. `jcore_spi_wait()` busy-polls the BUSY bit, `jcore_spi_program()` writes combined CS/speed control, `jcore_spi_chipsel()` manipulates the controller’s encoded CS bits, and `jcore_spi_txrx()` performs byte-at-a-time full-duplex transfers.
- Dependencies/integration: platform driver using one MMIO region, optional `ref_clk`, and the standard SPI controller hooks `transfer_one` and `set_cs`.
- Risks: transfer path is entirely synchronous and polling; timeout is a raw loop count, not time-based; driver assumes 8-bit transfers despite not advertising a BPW mask explicitly.
- Study notes: good minimal example of a controller that encodes both chipselect and baud divider in one control register and finalizes transfers directly from `transfer_one()`.
