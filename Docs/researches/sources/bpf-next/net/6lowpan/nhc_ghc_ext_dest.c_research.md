# Research: sources/bpf-next/net/6lowpan/nhc_ghc_ext_dest.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_ghc_ext_dest.c`
- Purpose: declares RFC7400 generic-header-compression destination extension handler metadata.
- Important symbols: ID/mask `0xb6/0xfe`, `ghc_ext_dest`.
- Dependencies: `nhc.h`.
- Integration role: registers RFC7400 ID mapping for `NEXTHDR_DEST`.
- Risks: callbacks are `NULL`; also conflicts at registry level with RFC6282 `nhc_dest` because both key on `NEXTHDR_DEST`.
- Study notes: this file shows the codebase models RFC7400 GHC as the same registry type as RFC6282 NHC.
