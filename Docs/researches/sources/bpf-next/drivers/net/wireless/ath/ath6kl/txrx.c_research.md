# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/txrx.c

Source group: `group-002751-e7a5cd6f70e8`
Grouped report: `Docs/researches/groups/group-002751-e7a5cd6f70e8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/txrx.c`
- Purpose: data/control transmit and receive paths, AP/U-APSD power-save queuing, IBSS endpoint mapping, HTC completion handling, RX buffer refill, and AMPDU/A-MSDU receive-side aggregation/reordering.
- Important symbols/config: `ath6kl_data_tx()` builds WMI data headers, handles checksum-offload metadata, maps access classes to HTC endpoints, and enqueues through HTC cookies. `ath6kl_rx()` strips HTC/WMI/meta headers, handles AP station power-save transitions, performs optional dot11/dot3 conversion, and runs reorder logic. Aggregation state is managed by `aggr_*` helpers and per-TID `hold_q`.
- Dependencies: depends on WMI helpers for header conversion, metadata handling, power-save commands, and pstream creation; on HTC for async tx/rx and endpoint flow control; on cfg80211/netdevice state managed elsewhere; on `init.c`’s `ath6kl_buf_alloc()` for receive buffer allocation.
- Integration role: this is the live data plane between Linux networking and firmware. It is also a major policy layer: AP multicast buffering, per-station U-APSD service periods, intra-BSS forwarding, checksum offload, and RX aggregation all live here.
- Risks: heavy flag/state coupling across `ar`, `vif`, and `sta`. Reorder logic is subtle and uses sliding windows plus timeout recovery; sequence handling bugs would manifest as drops, replays, or leaks. AP power-save code queues live skbs and management buffers under spinlocks, so teardown/recovery ordering matters. Some paths consume/requeue skbs conditionally, making ownership easy to misread.
- Study notes: split study into four passes: control tx/cookie accounting, normal data tx path, AP power-save/U-APSD behavior, and RX aggregation/reorder path. `ath6kl_tx_complete()` and `ath6kl_rx()` are the highest-value entry points for understanding steady-state behavior.
