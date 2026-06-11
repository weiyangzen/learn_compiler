# Research: sources/bpf-next/include/uapi/linux/igmp.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/igmp.h`
- Purpose: IGMP protocol wire-format structures and constants, including IGMPv3.
- Important symbols: `struct igmphdr`, `igmpv3_grec`, `igmpv3_report`, `igmpv3_query`; record types `IGMPV3_*`; message type constants `IGMP_HOST_*`, `IGMPV3_HOST_MEMBERSHIP_REPORT`, etc.; group address macros.
- Dependencies/integration: uses `linux/types.h` and endian bitfield handling from `asm/byteorder.h`; consumed by multicast routing/control code and packet parsers.
- Risks: bitfield layout in `igmpv3_query` is endian-sensitive; flexible arrays require careful bounds handling. Address macros use `htonl`, so caller context must respect host/network byte order.
- Study notes: distinguish wire headers from host-side membership state constants near the bottom.
