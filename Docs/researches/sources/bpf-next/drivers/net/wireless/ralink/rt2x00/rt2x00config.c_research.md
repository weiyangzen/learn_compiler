# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00config.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00config.c`
- Purpose: generic configuration translation layer from mac80211 concepts into RT2X00/RT2800 driver-facing configuration structures and device-state bookkeeping.
- Important symbols: `rt2x00lib_config_intf`, `rt2x00lib_config_erp`, `rt2x00lib_config_antenna`, `rt2x00lib_config`, and helper `rt2x00ht_center_channel`.
- Dependencies: mac80211 `ieee80211_conf`/`bss_conf`, RT2X00 timing constants and flags, queue stop/start helpers, link tuner reset logic, and per-driver config callbacks.
- Integration role: called by higher-level mac80211 glue to normalize interface type, TSF sync, ERP timing, channel/HT selection, power save/autowake, and antenna selection before invoking backend callbacks.
- Risks: antenna reconfiguration stops RX queue around the change and depends on correct radio-state checks. HT40 center-channel derivation is manual and warns on unknown channels; wrong tables in `spec.channels` would misconfigure RF.
- Study notes: this file is where core flags like `CONFIG_HT_DISABLED`, `CONFIG_CHANNEL_HT40`, `CONFIG_POWERSAVING`, and `CONFIG_MONITORING` are maintained.
