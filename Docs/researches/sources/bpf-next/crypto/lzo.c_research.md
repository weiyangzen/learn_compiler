# Research: sources/bpf-next/crypto/lzo.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/lzo.c`
Purpose: baseline LZO synchronous compression provider. Important symbols: mirrors `lzo-rle.c` but compression uses `lzo1x_1_compress_safe()`. Dependencies/integration role: same `scomp` plumbing, registered as `"lzo"`. Risks/study notes: same length-conversion caveat; no algorithm-specific sanity beyond underlying library return codes.
