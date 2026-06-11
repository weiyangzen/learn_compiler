# Research: sources/bpf-next/net/llc/llc_input.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_input.c`
- Purpose: minimal receive demux for all 802.2 traffic. It classifies frames to station, SAP, or connection handlers, while optionally cloning to a SAP-level `rcv_func`.
- Important symbols: handler registration APIs `llc_add_pack()`, `llc_remove_pack()`, `llc_set_station_handler()`; classifier `llc_pdu_type()`; frame normalizer `llc_fixup_skb()`; entry point `llc_rcv()`.
- Dependencies: uses global SAP lookup from `llc_core.c`, PDU decode helpers from `llc_pdu.h`, and registered handler vectors filled by `llc_sap.c`/`llc_conn.c`/`llc_station.c`.
- Integration role: first LLC layer after Ethernet demux. It strips LLC headers, trims payload for length-encoded 802.3 frames, and then hands ownership onward.
- Risks/study notes: the code intentionally drops promiscuous `PACKET_OTHERHOST` traffic. `llc_fixup_skb()` is subtle: it infers LLC header length from control bits, then may trim by 802.3 length field; malformed lengths are dropped early. Registration is lock-light, using memory barriers and `synchronize_net()` rather than explicit locking.
