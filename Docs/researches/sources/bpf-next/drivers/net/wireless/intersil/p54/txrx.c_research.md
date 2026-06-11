# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/txrx.c

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/txrx.c`
- Purpose: shared Prism54 MAC-layer TX/RX logic used across bus implementations.
- Important symbols: `p54_assign_address`, `p54_tx_pending`, `p54_tx_qos_accounting_alloc/free`, `p54_free_skb`, `p54_rx`, `p54_rx_data`, `p54_rx_control`, `p54_tx_80211`, `p54_tx_80211_header`.
- Dependencies: common driver state (`struct p54_common`), mac80211 TX/RX status APIs, firmware message formats from `lmac.h`.
- Integration role: owns firmware-memory allocation for pending TX frames, maps mac80211 metadata to Prism54 firmware headers, interprets RX control/data frames, and feeds status back to mac80211.
- Risks: TX memory management depends on sorted skb queue ranges and firmware req_id echoing; corruption here would cause overlap or leaks. RX/TX paths modify skb contents in place, including crypto IV/MIC adjustments for TKIP/CCMP/WEP.
- Study notes: `p54_rx()` return convention is transport-facing: zero means skb reusable, negative means handed upward. Survey/statistics accounting derives channel busy/active time from firmware samples and TSF deltas.
