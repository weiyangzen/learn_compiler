# Research: sources/bpf-next/include/uapi/linux/if_pppox.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_pppox.h`
- Purpose: generic AF_PPPOX address family definitions, primarily PPPoE/PPTP/L2TP addressing and PPPoE discovery/session framing.
- Important symbols: `AF_PPPOX` fallback define; `pppoe_addr`, `pptp_addr`; `sockaddr_pppox` and protocol-specific `sockaddr_pppol2tp*`; protocol IDs `PX_PROTO_*`; PPPoE tags/header and `PADI/PADO/PADR/PADS/PADT` codes.
- Dependencies/integration: includes Ethernet, interface name, IPv4/IPv6, and PPPoL2TP headers. Serves as umbrella PPP-over-X socket ABI.
- Risks: `__packed` socketaddr layout is ABI-critical; generic union-based `sockaddr_pppox` is frozen-size and explicitly called out as unsuitable for newer protocols, hence extra dedicated sockaddr structs.
- Study notes: separate discovery-plane PPPoE tag/header definitions from control-plane AF_PPPOX sockaddr types.
