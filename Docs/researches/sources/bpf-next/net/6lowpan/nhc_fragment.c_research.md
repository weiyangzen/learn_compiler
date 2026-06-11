# Research: sources/bpf-next/net/6lowpan/nhc_fragment.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_fragment.c`
- Purpose: declares RFC6282 Fragment Header NHC descriptor.
- Important symbols: ID/mask `0xe4/0xfe`, `NEXTHDR_FRAGMENT`.
- Dependencies: `nhc.h`.
- Integration role: module registration only.
- Risks: no actual compression/uncompression callbacks.
- Study notes: competes for the single `NEXTHDR_FRAGMENT` slot in the global registry.
