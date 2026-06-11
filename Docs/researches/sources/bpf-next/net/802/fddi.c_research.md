# Research: sources/bpf-next/net/802/fddi.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/802/fddi.c`
- Purpose: FDDI header construction, receive-type translation, and device allocation helpers.
- Important symbols: `fddi_header()`, exported `fddi_type_trans()`, `fddi_setup()`, exported `alloc_fddidev()`.
- Dependencies: FDDI device definitions, Ethernet protocol constants, socket buffer helpers.
- Integration role: transmit path builds either SNAP or 802.2 LLC header; receive path decodes header type, advances `skb`, and derives `skb->pkt_type`.
- Risks: receive path assumes mostly SNAP frames; unsupported/odd encapsulations get limited treatment. Unresolved destination returns negative header length like Ethernet.
- Study notes: `fddi_type_trans()` is the core demux hook for upper layers and checks broadcast/multicast/promiscuous cases manually.
