# Research: sources/binutils-gdb/gas/testsuite/gas/rx/rx-asm-good.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/rx/rx-asm-good.s`
Purpose: positive directive-rich RX assembler file. Symbols/config: `.INCLUDE ..FILE@.inc`, section/origin/globals, `.MREPEAT`, `.STK`, conditional assembly, anonymous labels `?`, many data pseudo-ops (`.ADDR`, `.BLK*`, `.BYTE`, `.DOUBLE`, `.FIXED`, `.FLOAT`, `.LWORD`, `.WORD`). Dependencies/integration: integrates include handling, expression evaluation, control directives, sections, and data emission. Risks/study: one of the more important RX directive tests; broad but not obviously architecture-instruction focused.
