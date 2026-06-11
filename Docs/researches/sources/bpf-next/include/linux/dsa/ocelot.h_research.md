# Research: sources/bpf-next/include/linux/dsa/ocelot.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dsa/ocelot.h`
Rich Ocelot/Seville DSA tagger helper header describing CPU injection/extraction header formats, packet-private control block layout, deferred transmit work, and bitfield pack/unpack accessors. Key symbols are `struct ocelot_skb_cb`, `OCELOT_SKB_CB`, the many `ocelot_xfh_get_*`/`ocelot_ifh_set_*` helpers, `ocelot_ptp_rew_op()`, and `ocelot_xmit_get_vlan_info()`. Dependencies span DSA, VLAN/bridge helpers, skbuff, packing helpers, kthread work; integration role is a shared hardware ABI layer for building/parsing 128-bit tag headers and integrating PTP/VLAN behavior with DSA. Risks/study notes: bit numbering is hardware-specific and dense, extraction/injection prefixes vary, helpers mutate SKBs by removing VLAN tags, and correctness depends on bridge VLAN awareness and PTP clone bookkeeping in `skb->cb`.
