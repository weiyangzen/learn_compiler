# Research: sources/bpf-next/net/6lowpan/nhc_ipv6.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_ipv6.c`
- Purpose: declares RFC6282 IPv6-in-IPv6 next-header compression metadata.
- Important symbols: ID/mask `0xee/0xfe`, `nhc_ipv6`, `NEXTHDR_IPV6`.
- Dependencies: `nhc.h`.
- Integration role: makes IPv6 encapsulation type recognizable to the NHC registry.
- Risks: callbacks are `NULL`; operational support is incomplete.
- Study notes: unlike UDP, pure metadata only.
