# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/power8.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/power8.s`
Purpose: very broad POWER8/VSX/HTM/vector update coverage. Symbols/config: HTM block, `rfebb/bctar*`, message ops, LE mode, quadword atomics, AES/SHA/vector integer, scalar single-precision VSX, many TAR branch aliases, `miso`. Integration role: major feature-gating and alias suite for POWER8. Risks/study: huge file; group by HTM, vector crypto, VSX scalar-SP, atomics, and branch aliases.
