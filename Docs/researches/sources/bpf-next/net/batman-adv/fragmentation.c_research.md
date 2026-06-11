# Research: sources/bpf-next/net/batman-adv/fragmentation.c

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/fragmentation.c`
- Purpose: receives, buffers, merges, forwards, and transmits batman-adv L2 fragments for oversized payloads.
- Important symbols/config: fragment-chain cleanup (`batadv_frag_clear_chain`, `batadv_frag_purge_orig`), receive buffering/merge (`batadv_frag_insert_packet`, `batadv_frag_merge_packets`, `batadv_frag_skb_buffer`), forward-without-merge (`batadv_frag_skb_fwd`), and transmit fragmentation (`batadv_frag_create`, `batadv_frag_send_packet`); bounded by `BATADV_FRAG_*`.
- Dependencies/integration: uses per-originator fragment tables, next-hop resolution from originator/routing state, and send helpers; mesh MTU logic in hard-interface code relies on the same fragmentation constants.
- Risks: incoming fragments are forcibly linearized; chains are bucketed by `seqno % BATADV_FRAG_BUFFER_COUNT`, so a reused bucket with a different sequence number clears prior state; mismatched `total_size`, duplicates, or oversized chains drop the whole chain; transmit path refuses more than 16 fragments.
- Study notes: receive path has three outcomes by design: merged skb, buffered fragment, or drop; transmit path fragments from the tail so the last fragment reuses the original skb.
