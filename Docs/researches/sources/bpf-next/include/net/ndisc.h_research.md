# Research: sources/bpf-next/include/net/ndisc.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/ndisc.h`
Purpose: IPv6 Neighbor Discovery protocol definitions plus extensible device-specific hooks. Important symbols include ICMP type/option constants, ND message structs, `ndisc_options`, `ndisc_ops`, numerous inline wrappers around device hooks, address-option sizing/parsing helpers, neighbor lookup helpers, and send/receive/update APIs. Dependencies are IPv6, ICMPv6, neighbor tables, netdevice, hash helpers, and optional 6LoWPAN support; integration role is the core ND contract between IPv6 stack, neighbor cache, and link-layer specific option handling. Risks/study notes: `ndisc_ops` callbacks allow per-device override of parsing/address generation, so behavior may vary significantly by link type; redirect vs non-redirect option paths are intentionally distinct; many helpers are `CONFIG_IPV6` gated.
