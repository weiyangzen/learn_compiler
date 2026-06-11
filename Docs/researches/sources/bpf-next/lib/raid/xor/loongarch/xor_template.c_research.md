# Research: sources/bpf-next/lib/raid/xor/loongarch/xor_template.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/loongarch/xor_template.c`
- Shared template implementing 2-5 source XOR loops over `LINE_WIDTH` chunks using macro-supplied load/XOR/store sequences.
- Important symbols are `XOR_FUNC_NAME(nr)`, `LD_INOUT_LINE`, `LD_AND_XOR_LINE`, and `ST_LINE`; every instantiation relies on the caller to define them correctly. Risk: there are no remainder paths, so size/alignment assumptions must be enforced by higher layers.
