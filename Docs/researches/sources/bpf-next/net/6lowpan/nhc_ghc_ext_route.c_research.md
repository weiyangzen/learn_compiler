# Research: sources/bpf-next/net/6lowpan/nhc_ghc_ext_route.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_ghc_ext_route.c`
- Purpose: declares RFC7400 routing extension header metadata.
- Important symbols: ID/mask `0xb2/0xfe`, `ghc_ext_route`.
- Dependencies: `nhc.h`.
- Integration role: registers GHC route-extension ID.
- Risks: no callbacks; one-handler-per-`nexthdr` constraint applies.
- Study notes: mirrors `nhc_routing.c` with alternate wire ID family.
