# Research: sources/binutils-gdb/gas/testsuite/gas/z80/z80n_all.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/z80n_all.s`
Purpose: exhaustive Z80N coverage including base Z80, IX/IY byte regs, weird indexed load-result ops, SLI aliases, and Next-specific instructions. Important symbols/configuration: `.org 0`; adds `ldix/ldws/ldirx/lddx/...`, `swapnib`, `mirror`, `nextreg`, `pixeldn`, `test`, bit shifts on `de`, `jp (c)`, `push immediate`, plus aliases `mlt`, `swap`, `tst`. Dependencies/integration: main acceptance corpus for Z80N backend extensions. Risks/study: dense but essential for distinguishing Z80N-only surface area.
