# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_rxreorder.c

Source group: `group-002826-c0e05dbf3392`
Grouped report: `Docs/researches/groups/group-002826-c0e05dbf3392_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_rxreorder.c`
- Purpose: RX-side 11n reorder engine plus A-MSDU dispatching and BA-response command generation.
- Important symbols/config: `mwifiex_11n_dispatch_amsdu_pkt()`, `mwifiex_11n_rx_reorder_pkt()`, reorder-table creation/deletion helpers, timer-based flush path, `mwifiex_cmd_11n_addba_{req,rsp_gen}()`, `mwifiex_ret_11n_addba_resp()`, and `mwifiex_11n_rxba_sync_event()`.
- Reorder model: each `(TA,TID)` gets a linear reorder window, simulated as circular by rotating the array when packets are dispatched. Timer expiry flushes buffered frames up to the last seen sequence number.
- Integration role: sits between firmware RX delivery and upper RX processing, and also manages RX-side BA negotiation state when ADDBA/DELBA flows occur.
- Dependencies: rx workqueue synchronization (`rx_proc_lock`/`rx_workqueue`), station sequence tracking, cfg80211/mac80211 A-MSDU conversion, WMM/BA tables, and firmware event TLVs.
- Risks: the reorder code is concurrency-heavy and timer-driven; deletion flushes pending packets before freeing state, so lock ordering with RX processing is critical. `MAX_TID_VALUE` is defined as `(2 << 11)` and `TWOPOW11` as `(2 << 10)`, which numerically equal 4096 and 2048; correct but easy to misread. `mwifiex_11n_rxba_sync_event()` does careful overflow checks, which suggests this event path is security-sensitive.
- Study notes: distinguish `PKT_TYPE_AMSDU` vs `PKT_TYPE_BAR` handling; BAR advances the window without enqueuing a payload.
