# Research: sources/binutils-gdb/gas/testsuite/gas/i386/fma.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/fma.s`
- Purpose: large positive coverage file for packed and scalar FMA3 instruction families across YMM/XMM widths and both syntaxes.
- Important symbols/config: `_start`; includes packed `pd/ps`, alternating add/sub forms, scalar `sd/ss`, and Intel syntax with explicit/bare memory references. Some register destinations intentionally vary (`%xmm7`) to broaden ModRM coverage.
- Dependencies/integration: major regression input for AVX/FMA opcode tables, operand ordering, vector width legality, and syntax parity.
- Risks/study notes: very repetitive; ideal for studying family structure, but omissions are hard to spot without comparing the 132/213/231 grids systematically.
