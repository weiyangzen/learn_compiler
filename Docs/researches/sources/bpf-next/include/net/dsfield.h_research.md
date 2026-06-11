# Research: sources/bpf-next/include/net/dsfield.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dsfield.h`
Purpose: inline helpers to read and modify the IPv4/IPv6 Differentiated Services field. Important symbols: `ipv4_get_dsfield()`, `ipv6_get_dsfield()`, `ipv4_change_dsfield()`, `ipv6_change_dsfield()`. Dependencies/integration: used by routing/tunneling/QoS code that needs DS/ECN inspection or mutation. Risks/study notes: IPv4 mutation performs manual incremental checksum repair; IPv6 mutation rewrites the first 16 bits of the header directly, so endian/mask correctness is essential.
