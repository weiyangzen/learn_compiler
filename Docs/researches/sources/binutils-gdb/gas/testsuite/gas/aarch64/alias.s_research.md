# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/alias.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/alias.s`
Broader alias-preference test covering rotate/extract, multiply aliases (`mul`, `mneg`, `smull`, `umull`, etc.), conditional-select aliases (`cinc`, `cset`, `cneg`, ...), `tst`/`mvn`/`mov`, and `sxtl`/`uxtl` via `shll #0`. Important configuration is that many lines intentionally mix canonical and alias spellings to ensure same encoding or preferred disassembly; study note: this file is central for `-Mno-aliases` behavior even though only source-side alias usage is visible here.
