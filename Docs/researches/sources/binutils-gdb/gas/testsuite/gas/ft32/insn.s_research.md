# Research: sources/binutils-gdb/gas/testsuite/gas/ft32/insn.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ft32/insn.s`
Purpose: macro-driven FT32 positive corpus covering ternary ALU, compare/test, loads/stores, jumps/calls, stack ops, address loads, constants, and string/stream instructions. Symbols/config: macros `TERNARY`, `RegUImm`, `CMPOP`; data label `dalabel`; text label `pmlabel`. Dependencies/integration: good backend smoke test for operand classes, size suffixes (`.l/.s/.b`), and label/immediate addressing. Risks/study: macro expansion is dense; boundary constants are more important than control flow.
