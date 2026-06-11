# Research: sources/bpf-next/net/core/timestamping.c

Source group: `group-004053-f92d75992b36`
Grouped report: `Docs/researches/groups/group-004053-f92d75992b36_research.md`

## `sources/bpf-next/net/core/timestamping.c`
- Purpose: PHY-level PTP timestamp support helpers for cloning TX packets for hardware timestamping and deferring RX timestamp processing.
- Important symbols: `classify`, `skb_clone_tx_timestamp`, `skb_defer_rx_timestamp`.
- Dependencies: PHY/hwtstamp provider model (`hwprov`, `phydev`, `mii_timestamper`), PTP packet classification via `ptp_classify_raw`, skb cloning with socket ownership, and Ethernet headroom assumptions.
- Integration role: adapts generic skb traffic to PHY-backed timestamp engines when the device/provider advertises PHYLIB timestamping.
- Risks: behavior depends on provider source matching `HWTSTAMP_SOURCE_PHYLIB`; RX path temporarily pushes/pulls `ETH_HLEN`, so malformed headroom can skip timestamping.
- Study notes: the TX path clones and hands ownership to PHY timestamp logic; the RX path may return `true` to indicate deferred completion by PHY code.
