# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/attach.c

Source group: `group-002746-d6bdfd0402b2`
Grouped report: `Docs/researches/groups/group-002746-d6bdfd0402b2_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/attach.c`
- Purpose: low-level hardware attach/detach path. It identifies MAC/RF revisions, runs a POST, initializes EEPROM/capabilities/crypto, programs PCIe SERDES, and leaves the chip in a minimally usable state.
- Important symbols: `ath5k_hw_post()` does register write/readback self-tests on `AR5K_STA_ID0` and `AR5K_PHY(8)` using variable and fixed patterns. `ath5k_hw_init()` sets driver defaults, derives `ah_version` from `ah_mac_srev`, picks descriptor ops, wakes the NIC, identifies RF silicon, rejects unsupported chips, initializes EEPROM/capabilities, enables crypto features, resets MAC/BSSID defaults, and initializes gain/NF/LED state. `ath5k_hw_deinit()` marks hardware invalid and frees EEPROM/RF-bank state.
- Dependencies/config: depends on `ath5k_hw_read_srev`, `ath5k_hw_nic_wakeup`, `ath5k_hw_radio_revision`, `ath5k_eeprom_init`, `ath5k_hw_set_capabilities`, and register definitions from `reg.h`. PCIe-specific SERDES programming is gated by `pci_is_pcie(pdev)` and AR5212-class hardware.
- Integration role: this is the hardware discovery phase called from `ath5k_init_ah()` in `base.c`; it populates the version/capability/function-pointer fields that later runtime paths rely on.
- Risks: chip/radio identification is heuristic-heavy and mixes MAC/PHY/RF revision fallbacks; POST and SERDES programming use hard-coded magic values; unsupported-device gating is broad (`AR5416`..before `AR2425`) and easy to regress when adding chips; deinit assumes interrupts are already down.
- Study notes: the radio-identification switch is the most important logic here. It explains how later code decides between 2-word vs 4-word descriptors, single-chip vs split radio, and feature availability.
