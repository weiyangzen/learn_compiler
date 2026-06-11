# Research: sources/binutils-gdb/gas/testsuite/gas/z80/z80_reloc.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80_reloc.s`
Purpose: relocation and shifted-symbol-expression coverage for Z80 backend. Important symbols: global `glb_proc`, `data8/16/24/32`, local `.L_proc/.L_label`, expressions like `>> 8`, `& 0xff`, `.d24/.d32`, `djnz start`. Dependencies/integration: stresses relocation generation across byte-sliced symbol references and mixed data widths. Risks/study: strong ABI/tooling testcase for reloc truncation and symbol arithmetic.
