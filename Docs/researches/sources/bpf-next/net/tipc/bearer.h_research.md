# Research: sources/bpf-next/net/tipc/bearer.h

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/tipc/bearer.h`
- Purpose: declares media and bearer abstractions, constants, and exported control/tx APIs for the bearer layer.
- Important symbols: `struct tipc_media_addr`, `struct tipc_media` callback table, `struct tipc_bearer`, media type constants (`ETH`, `IB`, `UDP`), broadcast/replicast support markers, and the bearer/media/netlink function declarations.
- Dependencies: TIPC core/netlink/message headers, generic netlink, sk_buff, and netdevice concepts.
- Integration role: defines the contract media backends must implement and the state generic TIPC code can rely on for transmission, addressing, discovery, and configuration.
- Risks/study notes: comments explicitly split media-initialized fields from generic fields; `MAX_MEDIA` and `MAX_BEARERS` are small fixed ceilings; `tipc_mtu_bad()` enforces a protocol-specific lower bound equal to header requirements.
