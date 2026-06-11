# Research: sources/bpf-next/net/batman-adv/send.c

Source group: `group-004029-9464dcd0383e`
Grouped report: `Docs/researches/groups/group-004029-9464dcd0383e_research.md`

## `sources/bpf-next/net/batman-adv/send.c`
- Purpose: transmit-side encapsulation, next-hop send, fragmentation handoff, and deferred forwarding/rebroadcast queue management.
- Important symbols: `batadv_send_skb_packet()` builds the outer Ethernet header and calls `dev_queue_xmit()`; `batadv_send_skb_to_orig()` resolves router via `batadv_find_router()` and fragments if MTU requires; `batadv_send_skb_{prepare_,}unicast[_4addr]()` build mesh headers; `batadv_forw_packet_*` manages queued broadcast/OGMv1 work items and purge/steal semantics.
- Dependencies/config: depends on routing, fragmentation, TT lookup, gateway client, DAT, hard-interface state, and `batadv_event_workqueue`; `CONFIG_BATMAN_ADV_BATMAN_V` updates per-neighbor last-unicast timestamps.
- Integration role: this is the common egress path used by routing, TP meter, TT TVLV replies, gateway delivery, and rebroadcast logic.
- Risks/study notes: nearly all APIs consume `skb` regardless of success, so callers must not reuse it; queue accounting via `queue_left` and “steal” markers is concurrency-sensitive; broadcast retransmit behavior depends on `if_out->num_bcasts` and wireless assumptions.
