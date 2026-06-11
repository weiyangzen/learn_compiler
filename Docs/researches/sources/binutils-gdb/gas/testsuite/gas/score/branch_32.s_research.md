# Research: sources/binutils-gdb/gas/testsuite/gas/score/branch_32.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/score/branch_32.s`
Purpose: comprehensive S+core branch relaxation coverage. Symbols/config: several macros for plain branches, register branches, compare-and-branch patterns, local labels, and `.skip`-controlled distance boundaries. Dependencies/integration: relaxation engine must choose 16b or 32b encodings based on exact reach and operand constraints. Risks/study: one of the most informative score tests due to explicit boundary engineering.
