# Research: sources/bpf-next/drivers/mmc/host/of_mmc_spi.c

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/of_mmc_spi.c`
- Purpose: OpenFirmware/firmware-node glue that synthesizes `mmc_spi_platform_data` for the generic MMC-over-SPI driver.
- Important symbols/configuration: `struct of_mmc_spi` embeds `mmc_spi_platform_data` plus card-detect IRQ. `mmc_spi_get_pdata()` lazily allocates/populates platform data from firmware properties; `mmc_spi_put_pdata()` frees it.
- Dependencies/integration: SPI core, MMC core voltage parsing via `mmc_of_parse_voltage()`, firmware property API, threaded IRQ registration for detect IRQ, and existing `dev->platform_data` conventions.
- Integration role: this file is not a host driver; it adapts OF-described SPI devices into the older platform-data contract expected by `mmc_spi`.
- Risks: relies on `dev->platform_data` ownership discipline; only sets a small subset of capabilities (`ocr_mask`, poll vs IRQ detect, high-speed caps); if allocation or voltage parsing fails, caller just receives `NULL`.
- Study notes: useful as a minimal example of firmware-to-platform-data shimming and of how MMC SPI card-detect can be represented either as IRQ-backed `init/exit` hooks or polling via `MMC_CAP_NEEDS_POLL`.
