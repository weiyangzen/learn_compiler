# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_tx.c

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_tx.c`
- Purpose: STA TX descriptor construction and null-data power-save signaling.
- Important symbols/configuration: `mwifiex_process_sta_txpd()` fills `struct txpd` with BSS identity, packet length/offset, priority, per-priority tx control, tx-status request flags, TDLS flag, and PPS/UAPSD last-packet indication; `mwifiex_send_null_packet()` builds a minimal TxPD-only frame; `mwifiex_check_last_packet_indication()` decides whether a last/null packet can be sent based on WMM queues and pending commands.
- Dependencies: uses `MWIFIEX_SKB_TXCB`, WMM delay computation, interface-specific `host_to_card`, and shared power-save flags like `pps_uapsd_mode`, `tx_lock_flag`, `sleep_period`.
- Integration role: STA-specific TXPD preparation under generic `mwifiex_process_tx()`, and part of firmware power-save handshake.
- Risks: NULL packet handling is tightly coupled to `data_sent`, port readiness, and `tx_lock_flag`; any mismatch can wedge traffic. Pad/alignment math assumes pre-reserved headroom is correct.
- Study notes: compare with `uap_txrx.c`’s `mwifiex_process_uap_txpd()`; fields are similar but not identical.
