# Research: sources/bpf-next/fs/jffs2/compr_rtime.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/compr_rtime.c`
- Purpose: implements the simple RTIME byte-oriented LZ77-ish compressor/decompressor.
- Important symbols/config: stack `positions[256]` tables, `jffs2_rtime_compress()`, `jffs2_rtime_decompress()`, and descriptor `jffs2_rtime_comp`.
- Dependencies: only basic kernel/JFFS2 headers and the compression registration API.
- Integration role: lightweight alternative codec with low complexity and no global workspace.
- Risks: decompressor trusts source stream shape and only bounds-checks output growth; compressor only emits useful output if every `(literal, runlen)` pair beats raw input; no explicit source-length guard in decompressor loop beyond `destlen`.
- Study notes: algorithm tracks the last position per byte value and encodes one literal plus one repetition count, so it is simple but specialized.
