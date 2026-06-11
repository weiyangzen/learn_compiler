# Research: sources/bpf-next/net/6lowpan/nhc_ghc_ext_frag.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_ghc_ext_frag.c`
- Purpose: declares RFC7400 fragmentation extension header metadata.
- Important symbols: ID/mask `0xb4/0xfe`, `ghc_ext_frag`.
- Dependencies: `nhc.h`.
- Integration role: registers GHC variant for `NEXTHDR_FRAGMENT`.
- Risks: same single-slot conflict and `NULL` callback limitations as other stubs.
- Study notes: length is `0`, so this is identification metadata only.
