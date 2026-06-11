# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/ahb.c

Source group: `group-002745-93b4d31b5abd`
Grouped report: `Docs/researches/groups/group-002745-93b4d31b5abd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/ahb.c`
Purpose: AHB/platform-bus backend for ath5k on AR231x/ATH25-style SoCs, handling board-config EEPROM/MAC access, MMIO setup, WMAC enablement, and platform driver registration.

Important symbols/configuration:
- Bus ops:
  - `ath5k_ahb_read_cachesize()`
  - `ath5k_ahb_eeprom_read()`
  - `ath5k_ahb_eeprom_read_mac()`
  - aggregated in `ath_ahb_bus_ops`.
- Probe/remove:
  - `ath_ahb_probe()` allocates `ieee80211_hw`, maps registers, gets IRQ, enables SoC WMAC access, and calls `ath5k_init_ah()`.
  - `ath_ahb_remove()` disables WMAC access, deinitializes hardware, unmaps IO, frees hw.
- `ath5k_hw_read_srev()` reads the MAC revision/device ID from platform data.

Dependencies:
- Platform data from `ath25_platform.h` via `struct ar231x_board_config`.
- Core ath5k pieces: `ath5k.h`, `debug.h`, `base.h`, `reg.h`.
- Linux platform bus, IO resource, MMIO, and mac80211 allocation APIs.

Integration role:
- Supplies the bus-specific `ath_bus_ops` implementation so the common ath5k core can read EEPROM/MAC data and initialize hardware on AHB-attached SoCs.

Risks:
- EEPROM bounds handling is delicate: `off` is applied as `u16` indexing and compared against a byte-end pointer; this is easy to misread and deserves scrutiny for edge conditions.
- Manual `ioremap`/`iounmap` and multi-step probe cleanup are correctable but non-devm and error-path sensitive.
- Hardware enable/disable logic branches on `bcfg->devid` and platform device ID; wrong platform data would misconfigure WMAC access.

Study notes:
- Good file to read after `Kconfig`/`Makefile`: it shows how `CONFIG_ATH5K_AHB` concretely plugs into ath5k core init.
