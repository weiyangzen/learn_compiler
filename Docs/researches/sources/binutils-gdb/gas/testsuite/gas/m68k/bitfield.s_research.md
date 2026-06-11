# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/bitfield.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/bitfield.s`
Purpose: tests bitfield operand syntax in old and alternate M68K forms. Important symbols/config: `bfexts`/`bfset` using `(%a0){offset:width}` and `%a0@,...` syntaxes with constant and register offsets/widths. Dependencies/integration: validates parser support for both canonical and legacy addressing spellings. Risks/study notes: expression parsing inside bitfield braces is the subtle part.
