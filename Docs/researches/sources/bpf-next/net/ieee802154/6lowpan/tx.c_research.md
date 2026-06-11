# Research: sources/bpf-next/net/ieee802154/6lowpan/tx.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/6lowpan/tx.c`
Transmit path: builds 6LoWPAN/802.15.4 headers, compresses IPv6, and fragments oversized datagrams. Important symbols are `lowpan_header_create()`, `lowpan_header()`, `lowpan_xmit()`, and fragmentation helpers `lowpan_alloc_frag()`, `lowpan_xmit_fragment()`, `lowpan_xmit_fragmented()`. It depends on neighbor discovery, generic lowpan compression, IEEE 802.15.4 header builders, and the private skb headroom convention storing `lowpan_addr_info` before `skb->data`. Risks are ABI-sensitive buffer layout and fragmentation math: the code assumes enough headroom for private address metadata, mixes compressed and original lengths to compute `dgram_offset`, and increments a per-device fragment tag without visible locking here.
