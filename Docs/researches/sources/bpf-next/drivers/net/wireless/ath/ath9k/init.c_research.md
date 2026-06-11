# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/init.c

Source group: `group-002763-f1b1fb13675c`
Grouped report: `Docs/researches/groups/group-002763-f1b1fb13675c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/init.c`
Purpose: module/bootstrap path for ath9k. It defines module params, low-level register access wrappers, DMA descriptor allocation, softc/hardware initialization, capability publication to mac80211/cfg80211, and module load/unload hooks.

Important symbols/configuration:
- Module params: `ath9k_debug`, `nohwcrypt`, `blink`, `led_active_high`, `btcoex_enable`, `bt_ant_diversity`, `ps_enable`, `use_msi`, optional `use_chanctx`.
- DMI quirk table `ath9k_quirks` forces MSI on select Dell systems via `set_use_msi()`.
- Register ops: `ath9k_ioread32`, `ath9k_iowrite32`, `ath9k_reg_rmw`, `ath9k_multi_ioread32`; serialization depends on `ah->config.serialize_regmode`.
- EEPROM/NVMEM/OF paths: `ath9k_eeprom_request()`, `ath9k_nvmem_request_eeprom()`, `ath9k_of_init()`.
- Device setup path: `ath9k_init_softc()` -> `ath9k_set_hw_capab()` -> `ath9k_init_device()`.

Dependencies:
- Linux device/firmware/OF/NVMEM/DMI/module APIs.
- ath9k HW/core helpers from `ath9k.h`: queue setup, DFS detector, BT coexistence, P2P, crypto, channel/rate init, regulatory, WoW, debugfs.
- mac80211/cfg80211 feature and interface-combination APIs.

Integration role:
- Central constructor/destructor for `struct ath_softc` and `struct ath_hw`.
- Bridges bus-specific code (`ath_pci_bus_ops`, AHB bus ops elsewhere) with common driver state.
- Publishes supported bands, iface combinations, WoW, antennas, powersave, channel-context support to mac80211.

Risks:
- DMA descriptor layout is hardware-sensitive; 4KB boundary skipping logic in `ath_descdma_setup()` is easy to break.
- EEPROM sourcing has several mutually exclusive paths (`EEPROM`, OF firmware blob, NVMEM blob); bad flag transitions (`AH_USE_EEPROM`, `AH_NO_EEP_SWAP`) would misconfigure calibration.
- Cleanup paths are asymmetric: `ath9k_eeprom_release()` runs on several error paths and assumes the firmware reference is valid to release.
- Capability exposure in `ath9k_set_hw_capab()` is compile-time and runtime gated; mismatch with actual HW support would surface as mac80211-level failures.

Study notes:
- Read this with `pci.c`, `main.c`, and `recv.c` to follow probe -> init -> register -> runtime flow.
- Track `common->bus_ops`, `common->ps_ops`, and `ah->reg_ops`; they are the main indirection seams.
- The `if_comb` / `if_comb_multi` tables define concurrency policy visible to userspace.
