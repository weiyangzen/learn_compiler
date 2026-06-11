# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/agg-rx.c

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/agg-rx.c`
- Purpose: generic RX A-MPDU reorder engine for mt76, including BAR handling, reorder-window buffering, timeout-driven release, and BA session start/stop lifecycle.
- Important symbols/config: `mt76_rx_aggr_reorder`, `mt76_rx_aggr_start`, `mt76_rx_aggr_stop`, `mt76_aggr_tid_to_timeo`, `struct mt76_rx_tid`, and delayed work `reorder_work`; timeouts are shorter for higher-priority TIDs (`tid >= 4`).
- Dependencies/integration/risk/study: depends on mac80211 sequence helpers, `wcid->aggr[]`, RCU, per-TID spinlocks, and `mt76_rx_complete`. It sits in the RX datapath after per-frame status decode but before frames are handed upward in order. Risks are silent drops for old/duplicate slots, sensitivity to correct SSN/window setup, and timeout-based release behavior that can affect latency; study the exact `head/size/seqno` transitions and BAR-driven `mt76_rx_aggr_check_ctl()`.
