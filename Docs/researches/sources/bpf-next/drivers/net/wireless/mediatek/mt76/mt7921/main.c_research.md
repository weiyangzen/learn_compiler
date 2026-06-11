# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/main.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/main.c`
- Purpose: mac80211-facing core operations for MT7921: HE capability population, start/stop, interface/STA lifecycle, channel changes, PM/monitor toggles, key install, BA setup, ROC, scan, CSA, SAR, AP mode, and rfkill polling.
- Important symbols: `mt7921_ops`, `mt7921_init_he_caps()`, `__mt7921_start()`, `mt7921_add_interface()`, `mt7921_mac_sta_add/remove/event()`, `mt7921_config()`, `mt7921_set_key()`, ROC/scan/channel-switch helpers.
- Dependencies: heavy use of mac80211 callbacks, mt76 common helpers, MCU command functions from `mcu.c`, and device capability bits from `mt7921.h`.
- Integration role: main policy/control layer between mac80211 and firmware/hardware; most user-visible wireless behavior is routed through this file.
- Risks: many state transitions depend on work/timer ordering and `MT76_STATE_*` bits; 6 GHz power-type handling is VIF-count-sensitive; key deletion intentionally skips some reassociation cases, which is security-motivated but subtle.
- Study notes: `mt7921_ops` is the roadmap. For review, follow callbacks from interface add -> station add/assoc -> start -> channel/PM paths.
