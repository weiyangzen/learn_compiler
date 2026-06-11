# Research: sources/bpf-next/net/mac802154/rx.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mac802154/rx.c`
- Purpose: receive-side parsing, filtering, LLSEC decryption, control-frame dispatch, and delivery to data sockets or monitor interfaces.
- Important symbols: `ieee802154_rx`, `ieee802154_rx_irqsafe`, `ieee802154_subif_frame`, beacon/MAC-command workers, `ieee802154_parse_frame_start`.
- Dependencies: CRC-CCITT, MAC header helpers, LLSEC decryptor, scanning/association helpers, interface lists under RCU.
- Integration role: IRQ-safe RX queues into a tasklet, then fan-out clones packets to active subinterfaces and monitors with filtering based on mode/state.
- Risks: comment notes decrypted payload is exposed while MAC security fields remain in header; queued beacon/MAC-command lists are simple linked lists with worker-driven draining, so backpressure/ordering deserve attention.
- Study notes: software FCS validation happens only when hardware filtering is disabled; beacon frames during scan and MAC commands are copied into async work items, while DATA frames go straight to `netif_receive_skb`.
