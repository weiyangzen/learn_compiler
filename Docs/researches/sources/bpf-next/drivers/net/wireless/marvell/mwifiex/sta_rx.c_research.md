# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_rx.c

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_rx.c`
- Purpose: STA RX fast path, from RxPD validation through Ethernet/SNAP reconstruction, gratuitous ARP/NA filtering, TDLS action extraction, rate histogram updates, and 11n reorder dispatch.
- Important symbols/configuration: `mwifiex_discard_gratuitous_arp()` filters ARP replies/requests with identical IPv4 src/dst and IPv6 neighbour advertisements with identical IPv6 src/dst when `priv->hs2_enabled`; `mwifiex_process_rx_packet()` converts firmware SNAP frames into Ethernet II when possible; `mwifiex_process_sta_rx_packet()` decides mgmt handling vs direct delivery vs reorder path.
- Dependencies: depends on RxPD layout, shared mgmt parser `mwifiex_process_mgmt_packet()`, TDLS support via `mwifiex_process_tdls_action_frame()`, reorder engine `mwifiex_11n_rx_reorder_pkt()`, and hist/rate utilities.
- Integration role: primary STA ingress path underneath generic `mwifiex_handle_rx_packet()`.
- Risks: parsing trusts RX metadata after only length/offset checks; the non-11n/direct-delivery condition is dense and easy to misread; TDLS peer signal and sequence updates happen opportunistically and could be easy to desynchronize if flags are wrong.
- Study notes: watch the distinction between `rx_pkt_hdr->eth803_hdr` before `skb_pull()` and the final skb contents after header chopping.
