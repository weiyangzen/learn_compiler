# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/txrx.c

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/txrx.c`
- Purpose: generic TX/RX dispatch shared by STA and uAP, plus TX queue draining and completion handling.
- Important symbols/configuration: `mwifiex_handle_rx_packet()` maps RxPD BSS identity to `priv` and dispatches to STA/uAP RX handlers; `mwifiex_process_tx()` prepares a packet, sends or enqueues it, and normalizes completion cases; `mwifiex_process_tx_queue()` drains `adapter->tx_data_q`; `mwifiex_write_data_complete()` updates stats, queue state, and frees skb; `mwifiex_parse_tx_status_event()` matches firmware tx-status tokens back to pending mgmt/EAPOL skbs.
- Dependencies: BSS lookup helpers, STA/uAP TXPD/RX handlers, interface `host_to_card`, cfg80211 tx-status reporting, and WMM queue accounting.
- Integration role: common data-plane glue between protocol-specific code and bus/interface implementations.
- Risks: completion semantics depend on return-code conventions from bus drivers (`0`, `-EINPROGRESS`, `-EBUSY`, `-ENOSR`, `-1`); `mwifiex_parse_tx_status_event()` manually memmoves out a broadcast address inserted by the driver, so frame layout assumptions must stay exact.
- Study notes: `mwifiex_write_data_complete()` is the main place where per-packet stats and queue wakeups converge; many error paths funnel through it.
