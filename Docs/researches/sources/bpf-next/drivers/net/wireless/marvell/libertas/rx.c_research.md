# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/rx.c

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/rx.c`
- Purpose: receive-side packet processing for classic Libertas, including normal Ethernet decapsulation and monitor-mode radiotap wrapping.
- Key symbols: `lbs_process_rxed_packet()`, `process_rxed_802_11_packet()`, `convert_mv_rate_to_radiotap()`, and local header structs `eth803hdr`, `rfc1042hdr`, `rxpackethdr`, `rx80211packethdr`.
- Dependencies/integration: consumes `struct rxpd` from `host.h`, mesh routing from `mesh.h`, and radiotap definitions from `radiotap.h`; called by all transports when data packets arrive.
- Risks/study notes: RX parsing trusts firmware-provided `pkt_ptr` enough to do pointer arithmetic after only coarse length checks; RFC1042/SNAP frames are rewritten in place into Ethernet II; monitor-mode signal strength is computed as `snr + nf` without extra interpretation.
