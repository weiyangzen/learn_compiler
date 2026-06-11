# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/rx_reorder.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/rx_reorder.c`
- Software receive reordering and Block Ack control for RX/TX aggregation when hardware reordering is unavailable or not used.
- Important symbols: 12-bit sequence helpers (`seq_less`, `seq_inc`, `seq_sub`), `wil_rx_reorder()`, `wil_rx_bar()`, `wil_tid_ampdu_rx_alloc/free()`, `wil_addba_rx_request()`, `wil_addba_tx_request()`.
- Depends on per-station reorder state (`sta->tid_rx[]`, `tid_rx_lock`), TX/RX op callbacks for extracting reorder metadata and sending BA responses, and network delivery via `wil_netif_rx_any()`.
- Integration role is on the NAPI RX path and the WMI BA negotiation path; it buffers out-of-order MPDUs, drops duplicates/old frames, and advances windows on BAR.
- Risks: the sequence space is only 12 bits, so window arithmetic is easy to mishandle; behavior diverges depending on `use_rx_hw_reordering`; multicast retry dedup has separate bookkeeping from normal reorder state.
- Study notes: `wil_agg_size()` constrains aggregation by both firmware capability and `mtu_max + WIL_MAX_MPDU_OVERHEAD`.
