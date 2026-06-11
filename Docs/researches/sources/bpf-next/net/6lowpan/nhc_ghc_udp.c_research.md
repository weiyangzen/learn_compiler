# Research: sources/bpf-next/net/6lowpan/nhc_ghc_udp.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_ghc_udp.c`
- Purpose: declares RFC7400 UDP compression metadata.
- Important symbols: ID/mask `0xd0/0xf8`, `ghc_udp`, `NEXTHDR_UDP`.
- Dependencies: `nhc.h`.
- Integration role: alternate UDP handler registration for RFC7400 GHC.
- Risks: directly conflicts with the implemented RFC6282 UDP handler in `nhc_udp.c` because registry key is `NEXTHDR_UDP`.
- Study notes: the code here makes the registry design limitation very visible.
