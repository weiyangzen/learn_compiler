# Research: sources/bpf-next/include/uapi/linux/mpls.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mpls.h`
- Purpose: MPLS label-stack UAPI: label entry layout, reserved labels, and AF-specific link statistics attributes.
- Important symbols/deps: `struct mpls_label`, mask/shift macros for label/TC/S/TTL fields, reserved label constants, netlink stats enums, and `struct mpls_link_stats`.
- Integration/risk/study notes: Bitfield extraction assumes wire-format packing in a 32-bit big-endian entry; the stats attribute enums show how MPLS data nests inside `IFLA_STATS_AF_SPEC`; study both packet-format and netlink-stat halves separately.
