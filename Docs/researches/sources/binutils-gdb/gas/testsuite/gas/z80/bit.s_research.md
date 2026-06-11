# Research: sources/binutils-gdb/gas/testsuite/gas/z80/bit.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/bit.s`
Purpose: exhaustive Z80 bit/res/set opcode coverage. Important symbols/configuration: `.org 0`; enumerates bits `0..7` across registers, `(hl)`, `(ix+5)`, `(iy+5)` for `bit`, `res`, `set`. Dependencies/integration: strong opcode table coverage. Risks/study: repetitive but high-value when auditing prefix encoding logic.
