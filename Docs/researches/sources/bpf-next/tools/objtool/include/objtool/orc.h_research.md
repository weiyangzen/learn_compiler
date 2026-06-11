# Research: sources/bpf-next/tools/objtool/include/objtool/orc.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/orc.h`
- Purpose: ORC unwind generation/dump API.
- Important symbols: `init_orc_entry()`, `orc_print_dump()`, `write_orc_entry()`.
- Dependencies: includes `objtool/check.h` for `instruction`/CFI types.
- Integration role: bridges instruction/CFI analysis to final `.orc_unwind` section emission and dump formatting.
- Risks/study notes: API assumes the architecture-specific `struct orc_entry` layout from included asm headers elsewhere.
