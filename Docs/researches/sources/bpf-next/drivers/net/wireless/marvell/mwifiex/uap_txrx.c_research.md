# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/uap_txrx.c

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/uap_txrx.c`
- Purpose: uAP-specific data forwarding, bridging, RX reorder handling, and AP TXPD construction.
- Important symbols/configuration: `mwifiex_handle_uap_rx_forward()` decides whether to forward packets upstack, clone/bridge them back into AP TX, or do both; `mwifiex_uap_queue_bridged_pkt()` reconstructs Ethernet headers, ensures headroom, marks `MWIFIEX_BUF_FLAG_BRIDGED_PKT`, updates per-sta stats, and queues to WMM; `mwifiex_process_uap_rx_packet()` validates UAP RxPD and optionally routes through reorder; `mwifiex_process_uap_txpd()` fills `struct uap_txpd`.
- Dependencies: WMM RA lists and queue accounting, station list, generic RX processing, 11n reorder, and generic TX completion.
- Integration role: AP data plane, especially intra-BSS forwarding and bridge-packet backpressure.
- Risks: bridge-packet pressure uses high/low thresholds with queue scavenging; queue cleanup walks RA lists under spinlock and may drop bridged packets to recover. Like STA RX, SNAP-to-Ethernet reconstruction depends on precise RxPD offsets and header assumptions.
- Study notes: there are two bridging styles here: `mwifiex_handle_uap_rx_forward()` for received raw firmware buffers and `mwifiex_uap_recv_packet()` for already-decoded Ethernet skbs.
