# Research: sources/bpf-next/include/uapi/linux/icmpv6.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/icmpv6.h`
Purpose: IPv6 ICMP protocol definitions including ND/router-advertisement bitfields and socket filters.
Important symbols: `struct icmp6hdr`, accessor macros (`icmp6_identifier`, `icmp6_router_pref`, etc.), ICMPv6 type/code constants, `ICMPV6_FILTER` and `struct icmp6_filter`, MLDv2 constants.
Dependencies/integration: Includes types and byte-order headers; used by networking stacks, raw-socket tools, and neighbor-discovery aware parsers.
Risks/study notes: Nested bitfields in `u_nd_advt` and `u_nd_ra` are endianness-sensitive. Macro aliases over union fields make the struct ergonomic but easy to misuse if raw layout assumptions are wrong.
