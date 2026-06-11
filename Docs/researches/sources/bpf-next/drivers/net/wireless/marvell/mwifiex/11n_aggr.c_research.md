# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_aggr.c

Source group: `group-002826-c0e05dbf3392`
Grouped report: `Docs/researches/groups/group-002826-c0e05dbf3392_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_aggr.c`
- Purpose: TX-side A-MSDU aggregation implementation for 11n.
- Important symbols/config: `mwifiex_11n_form_amsdu_pkt()`, `mwifiex_11n_form_amsdu_txpd()`, and `mwifiex_11n_aggregate_pkt()`.
- Packet shaping: each source Ethernet skb is rewritten into an A-MSDU subframe with DA/SA, length, RFC1042 SNAP header, payload, and 4-byte alignment padding; the final aggregate gets a firmware `txpd` prepended with BSS, priority, and packet-type metadata.
- Integration role: consumes per-RA WMM queues, builds a DMA-aligned aggregate skb sized by `adapter->tx_buf_size`, and hands it to the transport `host_to_card()` path, including USB-vs-non-USB differences.
- Dependencies: WMM RA-list locking/state, skb helpers, transport interface ops, `mwifiex_write_data_complete()`, and power-save helpers for U-APSD.
- Risks: lock choreography is delicate; the function intentionally releases `ra_list_spinlock` mid-path and revalidates the RA list via `mwifiex_is_ralist_valid()`. Any caller assumptions about lock ownership must match the `__releases` annotation. Aggregate bookkeeping uses `aggr_num * 2` in `tx_info_aggr->aggr_num` and `tx_queued`, which is non-obvious and worth tracing elsewhere.
- Study notes: headroom handling is transport-sensitive: the aggregate reserves interface header length plus `txpd`, then pushes bus headroom back just before submit.
