# Research: sources/bpf-next/fs/afs/protocol_uae.h

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/protocol_uae.h`
- Purpose: defines the Universal AFS Error code namespace.
- Important symbols/configuration: large enum of UAE-prefixed constants spanning traditional Unix errno semantics plus networking/storage cases.
- Dependencies: consumed by `misc.c` and likely RPC unmarshalling code elsewhere.
- Integration role: canonical remote error namespace that newer servers can return instead of older VICE-specific abort codes.
- Risks: only a subset is translated in the visible code; unsupported UAE values will fall back through generic error handling elsewhere.
- Study notes: primarily a lookup table; use it to decode raw abort values seen in traces or `/proc` diagnostics.
