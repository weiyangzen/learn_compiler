# Research: sources/bpf-next/lib/zlib_inflate/inftrees.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/inftrees.c`
- Builds canonical Huffman decode tables from code lengths for inflate, including root/subtable layout and validation of over-subscribed or incomplete trees.
- Key symbol is `zlib_inflate_table()` with supporting base/extra arrays for length and distance codes; it depends on `inftrees.h` and `linux/zutil.h`.
- Risks/study points: table-space accounting (`ENOUGH`, `MAXD`), incomplete-code handling, and the pointer-advancing `*table += used` contract are central to every dynamic-block decode.
