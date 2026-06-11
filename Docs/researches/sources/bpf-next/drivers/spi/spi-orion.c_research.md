# Research: sources/bpf-next/drivers/spi/spi-orion.c

Source group: `group-003307-7df4d193bf6a`
Grouped report: `Docs/researches/groups/group-003307-7df4d193bf6a_research.md`

## `sources/bpf-next/drivers/spi/spi-orion.c`
- Purpose: Marvell Orion/Armada SPI master with per-transfer register programming, polling-based PIO transfers, and a limited “direct access” mapped-write fast path.
- Important symbols/config: `struct orion_spi_dev` SoC capability table, `orion_spi_baudrate_set()`, `orion_spi_mode_set()`, `orion_spi_write_read_8bit()/16bit()`, `orion_spi_set_cs()`, and optional child `direct_access` windows.
- Dependencies/integration: platform SPI controller with runtime PM and OF match data. Child DT nodes can get direct-mode mappings by resource index derived from chip select.
- Risks: all normal transfers are synchronous polling with `udelay(1)` loops up to 2000 iterations per word. Direct mode only handles TX, only 8-bit words, and is disabled when `SPI_CS_WORD` is used. `orion_spi_setup()` manually calls runtime suspend/resume helpers under `CONFIG_PM`, which is unusual compared with standard PM API usage.
- Study notes: separate SoC-specific baud logic for `ORION_SPI` vs `ARMADA_SPI` is the main hardware-specific part. The Armada 380 50 MHz CPOL=CPHA=1 erratum workaround is explicitly encoded and worth tracing.
