# Research: sources/binutils-gdb/gas/testsuite/gas/mips/lineno.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/lineno.s`
Purpose: line/debug info regression using a small hand-written function pair (`main`, `g`) preceded by raw data words. Important symbols/config are `.globl`, `.ent/.end`, `.frame`, `.mask`, `.fmask`, and conventional prologue/epilogue code; study note is that real code follows non-code `.word`s, which can expose line-number or function-boundary bugs.
