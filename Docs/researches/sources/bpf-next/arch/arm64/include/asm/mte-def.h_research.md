# Research: sources/bpf-next/arch/arm64/include/asm/mte-def.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/mte-def.h`
- Purpose: common MTE constants and assembly preamble.
- Key symbols/config: `MTE_GRANULE_SIZE`, `MTE_TAG_SHIFT`, `MTE_TAG_MASK`, `MTE_PAGE_TAG_STORAGE`, and `__MTE_PREAMBLE`.
- Integration/risk/study: low-level constants reused by MTE/KASAN/MTE assembly; binary correctness depends on these matching the architectural MTE encoding.
