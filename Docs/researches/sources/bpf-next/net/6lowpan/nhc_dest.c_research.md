# Research: sources/bpf-next/net/6lowpan/nhc_dest.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_dest.c`
- Purpose: declares RFC6282 Destination Options NHC descriptor.
- Important symbols: ID/mask constants `0xe6/0xfe`, `LOWPAN_NHC(nhc_dest, ..., NEXTHDR_DEST, 0, ..., NULL, NULL)`.
- Dependencies: only `nhc.h`.
- Integration role: registers a placeholder handler for `NEXTHDR_DEST` matching RFC6282 ID space.
- Risks: both `compress` and `uncompress` are `NULL`, so registry presence advertises the ID but actual processing in `nhc.c` will fail with `-ENOENT` or `-ENOTSUPP`.
- Study notes: same pattern repeats across several extension-header stubs.
