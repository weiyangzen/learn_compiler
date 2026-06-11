# Research: sources/bpf-next/include/uapi/linux/if_pppol2tp.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_pppol2tp.h`
- Purpose: PPP-over-L2TP socket address structures and socket options.
- Important symbols: `pppol2tp_addr`, `pppol2tpin6_addr`, `pppol2tpv3_addr`, `pppol2tpv3in6_addr`; `PPPOL2TP_SO_*` socket options; deprecated debug categories mapping to `L2TP_MSG_*`.
- Dependencies/integration: depends on IPv4/IPv6 socket types and `linux/l2tp.h`; used by AF_PPPOX L2TP address wrappers in `if_pppox.h`.
- Risks: v2 uses 16-bit tunnel/session IDs, v3 uses 32-bit IDs; callers must select correct sockaddr type. `pid`/`fd` semantics tie the PPP socket to an underlying UDP/IP tunnel socket.
- Study notes: this header is transport-specific plumbing underneath generic PPPoX.
