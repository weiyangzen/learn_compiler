# Research: sources/bpf-next/net/6lowpan/nhc_ghc_ext_hop.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_ghc_ext_hop.c`
- Purpose: declares RFC7400 hop-by-hop extension header metadata.
- Important symbols: ID/mask `0xb0/0xfe`, `ghc_ext_hop`.
- Dependencies: `nhc.h`.
- Integration role: registers GHC hop extension ID.
- Risks: no implementation callbacks; registration collision possible with RFC6282 hop handler.
- Study notes: useful as a map of wire IDs even though behavior is stubbed.
