# Research: sources/bpf-next/drivers/spi/spi-apple.c

Source group: `group-003300-3f6fddfd1cdf`
Grouped report: `Docs/researches/groups/group-003300-3f6fddfd1cdf_research.md`

## `sources/bpf-next/drivers/spi/spi-apple.c`
- Purpose: Apple SoC SPI controller driver using the generic `spi_controller` API, with MMIO register programming, IRQ completion, and optional tight polling for very short transfers.
- Important symbols: `struct apple_spi` holds MMIO base, clock, and completion; `apple_spi_init()` establishes controller defaults; `apple_spi_prepare_message()` maps `SPI_CPHA`/`SPI_CPOL`/`SPI_LSB_FIRST`; `apple_spi_transfer_one()` is the main transfer engine; `apple_spi_wait()` switches between IRQ-driven and polled completion; `apple_spi_tx()`/`apple_spi_rx()` move typed words through FIFOs.
- Configuration details: register field macros model controller layout; word size is encoded in `APPLE_SPI_SHIFTCFG_BITS`, but transfer buffer access width is derived from `bits_per_word` as 1/2/4 bytes; timeout is fixed at `200ms` from worst-case hardware timing math.
- Dependencies/integration: depends on platform MMIO resource, one IRQ, one clock, DT compatibles `apple,t8103-spi` and `apple,spi`, Linux runtime PM (`auto_runtime_pm = true`), and the SPI core’s `prepare_message`, `set_cs`, `transfer_one` hooks.
- Risks: `words = t->len / bytes_per_word` silently truncates non-aligned lengths; polling heuristic is hard-coded from a 5us assumption; RX completion can race FIFO draining, handled only by a retry loop; warnings exist for FIFO under/overflow but no deeper recovery beyond stopping the transfer.
- Study notes: good example of hybrid polling/interrupt policy, explicit FIFO priming before `RUN`, and controller-specific CS handling through `APPLE_SPI_PIN` rather than fully delegating to GPIO CS.
