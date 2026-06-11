# Research: sources/bpf-next/drivers/tty/vt/conmakehash.c

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/vt/conmakehash.c`
- Host-side generator that parses a font map and emits the default console Unicode tables as C arrays.
- Important symbols: `unitable`, `unicount`, `getunicode()`, `addpair()`, and `main()`’s parser for glyph numbers, ranges, `idem`, and Unicode ranges. Output is `dfont_unicount[]` and `dfont_unitable[]`.
- Risks/study notes: it hardcodes a 256-glyph font model and caps each glyph at 255 Unicode mappings. Input errors abort the build with `EX_DATAERR`, so the data format is part of the build contract.
