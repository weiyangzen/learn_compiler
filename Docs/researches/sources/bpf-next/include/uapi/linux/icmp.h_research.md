# Research: sources/bpf-next/include/uapi/linux/icmp.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/icmp.h`
Purpose: IPv4 ICMP protocol definitions, message/code constants, packet structs, socket filter API, and RFC 4884/8335 extensions.
Important symbols: ICMP type/code macros, `struct icmphdr`, `ICMP_FILTER` and `struct icmp_filter`, plus extension structs `icmp_ext_hdr`, `icmp_extobj_hdr`, `icmp_ext_echo_iio`.
Dependencies/integration: Includes byte-order, `if.h`, and IPv6 address definitions for extension payloads. Used by raw sockets, packet parsers, and diagnostic tools.
Risks/study notes: Bitfield layout in `icmp_ext_hdr` depends on endian macros. Extension-object parsing is length/class-based, so consumers must not assume fixed payload sizes beyond the base headers.
