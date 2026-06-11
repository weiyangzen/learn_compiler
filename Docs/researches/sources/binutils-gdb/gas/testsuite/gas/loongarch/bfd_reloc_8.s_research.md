# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/bfd_reloc_8.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/bfd_reloc_8.s`
Purpose: tests 8-bit add relocation generation inside a macro-expanded metadata section. Important symbols/config: macro `UNWIND_HINT`, `.pushsection .discard.unwind_hints`, `.byte \type`, `.balign 4`, invocation with `type=ORC_TYPE_CALL`. Dependencies/integration: ties GAS macro expansion to BFD relocation selection (`BFD_RELOC_8`/`R_LARCH_ADD8`). Risks/study notes: the section-local label subtraction and byte fields are the interesting relocation boundary.
