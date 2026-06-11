# Research: sources/bpf-next/include/uapi/linux/in.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/in.h`
- Purpose: core IPv4 UAPI: protocol numbers, socket options, multicast membership structs, `sockaddr_in`, address-class macros.
- Important symbols: `IPPROTO_*` enum; `struct in_addr`; socket option constants `IP_*`, `MCAST_*`; multicast structs `ip_mreq`, `ip_mreqn`, `ip_msfilter`, `group_req`, `group_source_req`, `group_filter`; `in_pktinfo`; `sockaddr_in`; class/address macros like `IN_MULTICAST`, `INADDR_*`.
- Dependencies/integration: depends on libc-compat guards and `linux/socket.h`; shared across virtually all IPv4 socket consumers.
- Risks: many definitions are conditionally emitted via `__UAPI_DEF_*` to avoid libc clashes; flexible-array unions in filters need careful size macros. Socket option numbers are ABI-stable and heavily overloaded.
- Study notes: separate three domains: protocol/address constants, multicast request structs, and generic socket option IDs.
