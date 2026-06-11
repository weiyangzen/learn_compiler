# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/text-section-literals-3.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/text-section-literals-3.s`
Purpose: text-section literal auto-generation via `movi`. Important symbols: function `foo`, `movi a2, 0x12345678`. Dependencies/integration: likely checks whether assembler creates needed literal support in plain text. Risks/study: contrasts explicit `.literal` with auto-generated case.
