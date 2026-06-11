# Research: sources/bpf-next/net/ieee802154/6lowpan/Makefile

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/6lowpan/Makefile`
Build recipe for the 6LoWPAN-over-802.15.4 module, producing `ieee802154_6lowpan.o` from `core.o rx.o reassembly.o tx.o`. Integration role is to show the subsystem split: link management, RX path, fragmentation/reassembly, and TX path. Study note: useful as an architectural index.
