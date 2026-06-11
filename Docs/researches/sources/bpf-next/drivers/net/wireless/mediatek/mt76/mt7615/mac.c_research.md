# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mac.c

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mac.c`
Purpose: main MT7615-family MAC datapath and maintenance logic: RX parsing, TX descriptor/status handling, WTBL/rate/key programming, airtime accounting, adaptive sensitivity, survey/MIB updates, DFS radar control, PM work, and coredump aggregation.

Important symbols/configuration:
- Static DFS radar spec tables (`etsi_radar_specs`, `fcc_radar_specs`, `jp_radar_specs`) drive region-specific detection thresholds.
- RX path centerpiece is `mt7615_mac_fill_rx()`, which parses hardware RX descriptors/groups, decryption metadata, A-MSDU state, PHY rate info, checksum offload, and mesh header-translation reversal.
- TX path centers on `mt7615_mac_write_txwi()`, `mt7615_fill_txs()`, `mt7615_mac_add_txs()`, and token-free handling for completion.
- WTBL state management includes rate updates, key programming, BA sequence retrieval, and per-STA airtime polling.

Dependencies:
- Strongly coupled to `mac.h` bitfields, MCU helpers, mt76 queue/token/status APIs, and mac80211 RX/TX semantics.
- Uses kernel timing/workqueue/coredump APIs.

Integration role:
- Owns the hot path between DMA RX/TX buffers and mac80211-visible packets/status.
- Provides periodic maintenance via `mt7615_mac_work()`, PM helpers, survey updates, and DFS transitions.
- Exposes exported helpers used from `main.c`, `debugfs.c`, and MCU code.

Risks:
- Descriptor parsing is dense and error-prone; many early `-EINVAL` exits drop packets on malformed or unsupported metadata.
- Header translation reversal for mesh is delicate and mutates skb layout based on RXD state.
- Rate-set tracking uses TSF and dual-buffered `rateset[]`; races or timestamp mismatches can skew tx status accounting.
- DFS and PM logic interact with firmware state machines; failures can leave stale state bits.

Study notes:
- Best studied in slices: RX parse, TXWI/TXS, WTBL/rates, maintenance/PM, DFS.
- Many runtime counters in `struct mt7615_phy` are refreshed here, not in control-plane code.
