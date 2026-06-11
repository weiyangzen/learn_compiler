# Research: sources/bpf-next/net/6lowpan/nhc_hop.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_hop.c`
- Purpose: declares RFC6282 Hop-by-Hop Options NHC metadata.
- Important symbols: ID/mask `0xe0/0xfe`, `nhc_hop`.
- Dependencies: `nhc.h`.
- Integration role: registration stub for `NEXTHDR_HOP`.
- Risks: no actual processing callbacks.
- Study notes: same pattern as other RFC6282 extension-header stubs.
