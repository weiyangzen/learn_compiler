# Research: sources/bpf-next/include/uapi/linux/in6.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/in6.h`
- Purpose: IPv6 counterpart to `in.h`: address/socket structs, flow label API, protocol/socket option constants.
- Important symbols: `struct in6_addr`, `sockaddr_in6`, `ipv6_mreq`, `in6_flowlabel_req`; flowlabel constants; extension-header protocol constants; many `IPV6_*` socket options and PMTU values.
- Dependencies/integration: depends on `linux/libc-compat.h`; used by all IPv6-capable socket code.
- Risks: conditional `__UAPI_DEF_*` emission again matters for libc interop. `sockaddr_in6.sin6_flowinfo` is network byte order while some masks are host byte order, explicitly noted in comments.
- Study notes: treat RFC2292 legacy options and RFC3542 advanced API options as separate generations coexisting in one header.
