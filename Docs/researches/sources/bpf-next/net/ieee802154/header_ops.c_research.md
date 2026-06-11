# Research: sources/bpf-next/net/ieee802154/header_ops.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/header_ops.c`
Implements 802.15.4 MAC header serialization/parsing and payload-size calculation. Important routines are `ieee802154_hdr_push()/pull()/peek()/peek_addrs()`, beacon/MAC-command builders, security-header helpers, and `ieee802154_max_payload()`. It depends on public 802.15.4 structs and MAC/netdevice helpers, and is the binary-layout authority used by both lowpan TX and higher-level MAC management. Risks: many paths do raw `memcpy` into packed wire images, intra-PAN omission changes address lengths dynamically, and security-header lengths depend on mode tables.
