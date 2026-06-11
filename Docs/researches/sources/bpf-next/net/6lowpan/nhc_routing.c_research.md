# Research: sources/bpf-next/net/6lowpan/nhc_routing.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_routing.c`
- Purpose: declares RFC6282 Routing Header compression metadata.
- Important symbols: ID/mask `0xe2/0xfe`, `nhc_routing`.
- Dependencies: `nhc.h`.
- Integration role: registration stub for `NEXTHDR_ROUTING`.
- Risks: implementation absent; conflicts possible with RFC7400 route-extension module.
- Study notes: same module pattern as adjacent files.
