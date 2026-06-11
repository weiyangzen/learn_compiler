# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/spi.c

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/spi.c`
- Purpose: SPI transport/backend for WILC chips; handles device power GPIOs, SPI framing, CRC7/CRC16 protocol negotiation, register/DMA transfers, retries/resets, and registers the SPI bus driver plus `wilc_hif_spi`.
- Important symbols: module params `enable_crc7`/`enable_crc16`; `wilc_spi`, protocol command constants (`CMD_DMA_*`, `CMD_SINGLE_*`, `CMD_RESET`); low-level helpers `wilc_spi_tx`, `wilc_spi_rx`, `wilc_spi_tx_rx`; bus ops `wilc_spi_read_reg/write_reg`, `wilc_spi_read/write`, `wilc_spi_configure_bus_protocol`.
- Dependencies/integration: uses Linux SPI, CRC7, CRC-ITU-T, GPIO descriptor, and clock APIs; integrates with the same WILC core hooks as SDIO via `wilc_cfg80211_init/register`, `wilc_get_chipid`, `wilc_load_mac_from_nv`, and `wilc_hif_func`.
- Risks/study notes: several command paths treat protocol mismatches as fatal and recover by `CMD_RESET`; `resume` parameter in `wilc_spi_init` is unused; `wilc_spi_configure_bus_protocol()` probes current CRC state by attempting reads with two CRC7 settings, which is subtle and worth tracing before modifying bus bring-up.
