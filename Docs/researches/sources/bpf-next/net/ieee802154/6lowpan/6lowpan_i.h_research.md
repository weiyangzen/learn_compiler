# Research: sources/bpf-next/net/ieee802154/6lowpan/6lowpan_i.h

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/6lowpan/6lowpan_i.h`
Internal 6LoWPAN header for IEEE 802.15.4 support. It defines RX-result enums, fragmentation dispatch values, fragment queue key/wrapper structs, and the internal function surface for RX, TX, fragmentation, and IPHC decompression. Dependencies include IEEE 802.15.4 netdev APIs, inet fragmentation, and generic 6LoWPAN helpers. Integration-wise it is the shared contract across `core.c`, `rx.c`, `tx.c`, and `reassembly.c`; study this first to map data/control flow.
