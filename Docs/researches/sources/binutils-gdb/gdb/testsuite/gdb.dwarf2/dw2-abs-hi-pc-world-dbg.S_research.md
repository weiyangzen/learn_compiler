# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-abs-hi-pc-world-dbg.S

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-abs-hi-pc-world-dbg.S`
Purpose: same pattern as the `hello` debug companion, but for `world`. It supplies absolute `DW_AT_high_pc`-style DWARF and a matching line table.
Important symbols/configuration: `WORLD_START`, `.world0`, `.world1`, `WORLD_END`. Dependencies/integration: links against `dw2-abs-hi-pc-world.c`. Risks/study notes: validates that multiple CUs/subprograms with absolute high PCs coexist cleanly.
