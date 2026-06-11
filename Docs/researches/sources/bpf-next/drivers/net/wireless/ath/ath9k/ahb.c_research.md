# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ahb.c

Source group: `group-002752-0e13ad6937cf`
Grouped report: `Docs/researches/groups/group-002752-0e13ad6937cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ahb.c`
- Purpose: AHB/platform-bus glue for ath9k on SoC-integrated radios described via device tree.
- Important symbols: `ath9k_of_match_table` maps DT compatibles to device IDs; `ath_ahb_bus_ops` supplies bus callbacks; `ath_ahb_probe()` allocates `ieee80211_hw`, maps MMIO, requests IRQ, and calls `ath9k_init_device()`; `ath_ahb_remove()` tears everything down.
- Dependencies/integration: depends on OF/platform APIs, mac80211 `ieee80211_alloc_hw()`, ath9k core entry points (`ath9k_fill_chanctx_ops()`, `ath9k_init_device()`, `ath9k_deinit_device()`), and bus-agnostic ops consumed by the core.
- Behavioral note: EEPROM reads are intentionally unsupported here (`ath_ahb_eeprom_read()` always errors), implying calibration/config must come from an external mechanism appropriate to the SoC platform.
- Risks: probe ordering is straightforward, but failure handling assumes `request_irq()` precedes device init and must be undone manually. Since EEPROM access is stubbed out, platform integration quality depends on outside provisioning.
- Study notes: this is pure transport/platform attach code. It is useful for understanding how ath9k core gets instantiated outside PCI, but nearly all radio behavior lives elsewhere.
