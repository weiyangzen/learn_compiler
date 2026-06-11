# Research: sources/bpf-next/net/6lowpan/nhc_mobility.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_mobility.c`
- Purpose: declares RFC6282 Mobility Header compression metadata.
- Important symbols: ID/mask `0xe8/0xfe`, `nhc_mobility`.
- Dependencies: `nhc.h`.
- Integration role: registration stub for `NEXTHDR_MOBILITY`.
- Risks: no compress/uncompress implementation.
- Study notes: another protocol ID mapping entry.
