# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/scan.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/scan.c`
- Purpose: generic mt76 hardware-scan orchestration, including offchannel transitions, probe request injection, beacon waiting on passive/radar channels, and scan completion cleanup.
- Important symbols/integration: `mt76_hw_scan`, `mt76_scan_work`, `mt76_scan_send_probe`, `mt76_scan_rx_beacon`, and `mt76_abort_scan`; it depends on mac80211 scan requests, `mt76_set_channel`, `mt76_offchannel_notify`, and vif/phy link helpers. Risks/study notes: scan state is split across `dev->scan`, `scan_lock`, delayed work, and phy flags; completion suppresses `ieee80211_scan_completed()` during MCU reset, and passive-channel probing is gated by a beacon-first path.
