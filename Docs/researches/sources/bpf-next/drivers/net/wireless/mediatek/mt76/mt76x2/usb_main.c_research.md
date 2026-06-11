# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_main.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_main.c`
Purpose: mac80211 operation table and main runtime control flow for MT76x2U.

Important symbols/configuration: `mt76x2u_start()` starts MAC and schedules `mac_work`; `mt76x2u_stop()` stops TX and hardware; `mt76x2u_set_channel()` disables TBTT, stops MAC, calls PHY channel programming, resets channel counters, resumes MAC, and reenables TBTT; `mt76x2u_config()` updates promiscuous filter state and transmit power, including SAR adjustment and 2x2 per-chain conversion (`-6` dB).

Dependencies: mac80211 `ieee80211_ops`, mt76x02 core helpers for TX/filter/BSS/scan/station/key handling, and MT76x2-specific channel/txpower routines.

Integration role: this is the operational face exposed to mac80211 once USB registration succeeds.

Risks: power-level handling assumes 2x2 chain split; monitor-mode branch toggles promisc based on current `IEEE80211_CONF_MONITOR` flag and should be read carefully; channel update occurs after mutex unlock via `mt76_update_channel()`.

Study notes: most ops are inherited from shared mt76x02 code; device-specific logic is concentrated in start/stop/config/channel.
