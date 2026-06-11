# Research: sources/bpf-next/drivers/mmc/host/mmc_spi.c

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/mmc_spi.c`
- Purpose: SPI transport implementation for SD/MMC cards, translating MMC requests into SPI command/response/data-token transactions while keeping chip select active across multi-message exchanges.
- Important symbols: `struct mmc_spi_host` bundles SPI messages/transfers, scratch space, all-ones TX buffer, and optional platform hooks; major protocol helpers are `mmc_spi_command_send()`, `mmc_spi_response_get()`, `mmc_spi_readblock()`, `mmc_spi_writeblock()`, and `mmc_spi_data_do()`.
- Configuration behavior: supports SPI-specific response types (`R1/R1B/R2/R3` via MMC SPI flags), CRC7/CRC16 handling, multiblock stop tokens, power sequencing, card-detect IRQ via platform glue, and clock/mode adjustments through `set_ios`.
- Dependencies: SPI core with full-duplex support, MMC core SPI response conventions, CRC helpers, scatterlist/page mapping, optional platform data (`mmc_spi_platform_data`) for power/card-detect, and GPIO-based CD/RO helpers.
- Integration role: this is a full `spi_driver` exposing an `mmc_host` on top of a raw SPI device; it serializes access with `spi_bus_lock()` because MMC-over-SPI requires chip-select continuity across multiple protocol phases.
- Risks/study notes: the driver contains numerous robustness hacks for non-compliant cards, including shifted responses/tokens, extra busy bytes, and CRC retry loops on data errors. It assumes the SPI bus segment is effectively dedicated because shared-bus CS policy is incompatible with this multi-message protocol style.
