# Research: sources/binutils-gdb/gas/testsuite/gas/sh/sh2a.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh2a.s`
Purpose: positive coverage for SH2A new instructions and larger displacement forms. Important symbols/config: bit operations (`band/bset/...`), `clips/clipu`, `divs/divu`, large-disp `fmov`/`mov`/`movu`, `jsr/n`, `ldbank/stbank`, `movi20/movi20s`, `movml/movmu`, `mulr`, `resbank`, `rtv/n`, `stc tbr`. Dependencies/integration: validates SH2A opcode table extensions, scaled displacement rules, and special-register syntax. Risks/study notes: broad but not exhaustive; especially valuable for odd forms like `@@(255*4,tbr)` and 20-bit immediates.
