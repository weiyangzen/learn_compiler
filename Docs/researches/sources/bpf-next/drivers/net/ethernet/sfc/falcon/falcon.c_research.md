# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/falcon.c

Source group: `group-002639-76dcc9f60743`
Grouped report: `Docs/researches/groups/group-002639-76dcc9f60743_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/falcon.c`
- Purpose: Falcon/SFC4000 NIC-specific top-level driver logic. This file ties together reset/probe, SPI/NVRAM access, MDIO/PHY access, XMAC/XAUI configuration, stats DMA, interrupt handling, board/NVRAM discovery, and revision-specific `ef4_nic_type` registration for Falcon A1 vs B0.
- Important symbols/config:
  - `falcon_stat_desc[]`, `falcon_stat_mask[]`, `FALCON_MAC_STATS_SIZE`: define hardware/DMA-backed MAC stats layout and software-derived stats.
  - SPI/NVRAM structures and constants: `falcon_nvconfig`, `falcon_nvconfig_board_v2/v3`, `SPI_DEV_TYPE_*`, `FALCON_NVCONFIG_*`, `large_eeprom_type`, `default_flash_type`.
  - I2C bit-bang adapter: `falcon_setsda/getsda/setscl/getscl`, `falcon_i2c_bit_operations`.
  - Reset and port bring-up: `falcon_reset_hw()`, `__falcon_reset_hw()`, `falcon_reconfigure_port()`, `falcon_reconfigure_xmac()`, `falcon_reset_macs()`, `falcon_reset_xaui()`.
  - Stats lifecycle: `falcon_stats_request()`, `falcon_stats_complete()`, `falcon_start_nic_stats()`, `falcon_stop_nic_stats()`.
  - Revision dispatch: `falcon_a1_nic_type`, `falcon_b0_nic_type`.
  - Conditional MTD support under `CONFIG_SFC_FALCON_MTD`: `falcon_mtd_probe/read/write/erase/sync`.
- Dependencies/integration:
  - Relies heavily on `ef4_*` register access/helpers, common farch queue/event/filter code, PHY ops selected in `falcon_probe_port()`, and board ops from `falcon_probe_board()`.
  - Reads hardware identity/config from SPI flash/EEPROM via `falcon_probe_spi_devices()` and `falcon_probe_nvconfig()`, then uses that to set `phy_type`, MDIO address, MAC address, board revision, and SPI device geometry.
  - Exposes per-revision behavior through `struct ef4_nic_type`, so core driver code can call generic hooks while this file supplies Falcon-specific implementations.
- Risks/fragile areas:
  - Many ordering-sensitive hardware sequences use sleeps/barriers (`wmb`, `rmb`, `msleep`, `schedule_timeout_uninterruptible`); incorrect reordering would break stats DMA, interrupts, or reset.
  - SPI paths do software verify after write/erase and use coarse polling loops; failures can leave NVRAM/flash operations partial.
  - Link bring-up is workaround-heavy (`falcon_xmac_link_ok_retry()`, repeated XAUI resets), reflecting flaky hardware behavior.
  - Reset paths treat `RESET_TYPE_WORLD` specially with paired `pci_save_state`/`pci_restore_state`; error-path symmetry matters.
  - Stats logic depends on `stats_disable_count` discipline; several functions warn if called with inconsistent state.
- Study notes:
  - Good entry points are `falcon_probe_nic()`, `falcon_probe_nvconfig()`, `falcon_probe_port()`, and the two `falcon_*_nic_type` tables.
  - The file distinguishes Falcon A1 vs B0 throughout: interrupt mode, RSS support, filter exposure, RX scatter, MAC reset behavior, and legacy IRQ ack handling.
  - The NVRAM checksum logic is version-sensitive: v2/v3 checksum covers board struct onward, v4+ covers the whole 0x400-byte region.
