# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/Makefile

Source group: `group-002752-0e13ad6937cf`
Grouped report: `Docs/researches/groups/group-002752-0e13ad6937cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/Makefile`
- Purpose: object composition for ath9k, ath9k_hw, ath9k_common, ath9k_htc, and the PCI EEPROM loader.
- Important configuration mapping: `ath9k-y` defines the core PCI/AHB mac80211 driver pieces; `ath9k_hw-y` contains chipset/HAL-style register logic; `ath9k_common-y` holds shared support; `ath9k_htc-y` is the USB/HTC variant. Feature flags append `mci.o`, `wow.o`, `dfs.o`, `rng.o`, `debug.o`, `common-spectral.o`, etc.
- Integration role: this is the concrete bridge from Kconfig symbols to link-time driver shape. It shows ath9k and ath9k_htc sharing `ATH9K_HW` and `ATH9K_COMMON` while keeping separate transport/front-end objects.
- Dependencies: directly tied to the symbols declared in `Kconfig`, especially `CONFIG_ATH9K_*`, `CONFIG_ATH9K_HTC_*`, and `CONFIG_ATH9K_COMMON_*`.
- Risks: conditional object selection means behavior and available symbols vary materially by config; investigations must account for which objects are actually linked for a given kernel build.
- Study notes: use this as the map for source ownership. It quickly tells you whether a behavior lives in the common layer, hardware layer, bus glue, or the HTC USB stack.
