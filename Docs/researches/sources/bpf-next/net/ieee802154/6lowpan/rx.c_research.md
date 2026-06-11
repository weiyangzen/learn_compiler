# Research: sources/bpf-next/net/ieee802154/6lowpan/rx.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/6lowpan/rx.c`
Ingress dispatcher from raw IEEE 802.15.4 frames to IPv6/6LoWPAN processing. It validates MAC/header constraints in `lowpan_rx_h_check()`, attaches the skb to the lowpan netdevice in `lowpan_rcv()`, and then runs a prioritized handler chain for IPHC, fragmentation, raw IPv6, and several explicitly unsupported dispatch types. Dependencies include MAC802154 helpers, generic 6LoWPAN compression code, and the reassembly module. Risks: dispatch parsing is byte-oriented and unsupported formats are dropped with warnings; buffer sharing/unsharing decisions are performance-sensitive and correctness depends on manipulating the right header pointers.
