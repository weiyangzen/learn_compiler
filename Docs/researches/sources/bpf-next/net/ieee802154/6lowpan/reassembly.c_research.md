# Research: sources/bpf-next/net/ieee802154/6lowpan/reassembly.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/6lowpan/reassembly.c`
Implements 6LoWPAN fragment reception, inet-frag queue management, reassembly, and related sysctls/per-net state. Key symbols are `fq_find()`, `lowpan_frag_queue()`, `lowpan_frag_reasm()`, `lowpan_get_cb()`, `lowpan_frag_rcv()`, and the `lowpan_frags`/pernet/sysctl setup. Dependencies are heavy on generic IP fragment infrastructure, jhash/rhashtable, 6LoWPAN RX helpers, and IEEE 802.15.4 address parsing. Risks center on fragment queue correctness and memory pressure: offsets are in 8-byte units, FRAG1 gets early protocol handling before full reassembly, and error paths free or enqueue SKBs with subtle ownership conventions.
