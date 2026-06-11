# Research: sources/elfutils/tests/asm-tst2.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/asm-tst2.c`
- Purpose: tests subsections and string insertion order/packing within a single `.data` section.
- Important symbols: `asm_newsubscn`, `asm_addstrz`, and explicit offset/size checks against the merged data-section contents.
- Dependencies: same `libasm`/`ebl`/`libelf` stack as `asm-tst1`.
- Integration role: validates subsection concatenation semantics and output layout.
- Risks: exact expected offsets assume a particular concatenation order and alignment strategy.
- Study notes: `scn1` and `scn2` end up in one ELF section; this test is about assembler-internal subsection scheduling, not multiple ELF sections.
