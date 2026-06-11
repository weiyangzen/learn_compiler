# Research: sources/binutils-gdb/gas/testsuite/gas/xgate/insns.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xgate/insns.s`
Purpose: mixed control-flow/symbolic-immediate test for XGATE. Important symbols: `_start`, `Loop`, `Stop`, `test`, global `test2`, `.bss` symbol `block`; includes immediate references like `#block+1024`, `#24+_start-44`. Dependencies/integration: stresses symbol arithmetic, branching, and section references. Risks/study: useful smaller counterpart to `all_insns.s` with more reloc-style expressions.
