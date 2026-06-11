# Research: sources/binutils-gdb/gas/testsuite/gas/z80/z80_op_ii_ld.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80_op_ii_ld.s`
Purpose: coverage for uncommon indexed-memory rotate/bit ops that also load result into a register. Important symbols/configuration: `.org 0`; exhaustive matrix over `RLC/RRC/RL/RR/SLA/SRA/SLI/SRL/RES/SET` on `(ix+8)`/`(iy+8)` with destination registers `a..l`. Dependencies/integration: important for DD/FD CB-prefixed op encodings with destination register field. Risks/study: high-value niche encoding testcase.
