# Research: sources/binutils-gdb/gas/testsuite/gas/i386/gfni.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/gfni.s`
- Purpose: tests GFNI instruction parsing in AT&T and Intel syntax.
- Important symbols/config: `_start`; `gf2p8mulb`, `gf2p8affineqb`, `gf2p8affineinvqb`; immediate forms use both hex and decimal literals; displacement example at `2032(%edx)`.
- Dependencies/integration: exercises newer opcode-table entries plus immediate-operand ordering in both syntax dialects.
- Risks/study notes: coverage is intentionally small; enough to validate recognition and operand ordering, not the full width/EVEX/VEX space.
