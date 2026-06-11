# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mac.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mac.c`
Purpose: MAC datapath, RX/TX descriptor handling, statistics, watchdog/reset/recovery, radar/DFS control, TWT scheduling, and miscellaneous runtime maintenance for mt7915-class devices.

Important symbols/configuration: DFS radar spec tables for ETSI/FCC/JP; `mt7915_rx_get_wcid()` handles multicast-to-vif fallback; `mt7915_mac_sta_poll()` updates airtime/GI/ACK signal from WTBL counters; `mt7915_mac_fill_rx()` is the core RX descriptor parser, handling band selection, checksum/FCS/MIC/decrypt flags, optional header translation reversal, radiotap HE decode, A-MSDU state, and WED PPE tagging; `mt7915_tx_prepare_skb()` builds TXWI + connac firmware TXP and consumes tx tokens; `mt7915_mac_tx_free[_v0]()` reclaims tokens from firmware free notifications; `mt7915_rx_check()`/`queue_rx_skb()` dispatch packet types; statistics functions update MIB counters and noise floor; reset code spans `mt7915_reset()`, `mt7915_mac_reset_work()`, `mt7915_mac_full_reset()`, and `mt7915_mac_dump_work()`; TWT logic validates requests, allocates flow IDs/table IDs, schedules agreements, and tears them down.

Dependencies: mt76 connac2 TX/RX helpers, DMA queue/token APIs, mac80211 station/TWT APIs, coredump hooks, MCU control for SER/DFS/TWT/rate control, and many chip-family-specific registers.

Integration role: this is the runtime core of the mt7915 family driver, linking firmware events, DMA completions, mac80211-facing RX/TX semantics, watchdog work, and recovery.

Risks: descriptor parsing is complex and security-sensitive; many branches depend on packet type, header translation, cipher mode, and silicon generation; reset/recovery paths interleave NAPI, worker, WED, DMA, firmware, and queue state; TWT scheduling relies on in-driver linked-list ordering and agreement limits.

Study notes: high-value study areas are `mt7915_mac_fill_rx()` for receive ABI, `mt7915_mac_tx_free()` for completion semantics, and `mt7915_mac_reset_work()` for firmware-driven recovery flow.
