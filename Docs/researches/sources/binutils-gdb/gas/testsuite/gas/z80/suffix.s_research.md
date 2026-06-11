# Research: sources/binutils-gdb/gas/testsuite/gas/z80/suffix.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/suffix.s`
Purpose: numeric literal suffix parsing test. Important symbols: label `1010`; literals with `B/b/Q/q/O/o/D/d/H/h/f` suffixes. Dependencies/integration: validates radix and local-forward-suffix parsing ambiguities. Risks/study: especially relevant because `f` can also denote forward numeric labels in some assemblers.
