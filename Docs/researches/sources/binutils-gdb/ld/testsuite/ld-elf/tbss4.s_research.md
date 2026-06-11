# Research: sources/binutils-gdb/ld/testsuite/ld-elf/tbss4.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-elf/tbss4.s`
Purpose: writable `.gcc_except_table`, aligned `.tbss`, data byte, and `_start`; comments explain it is crafted so PT_TLS and neighboring PT_LOAD alignment can shift `.tbss`. It is a nuanced segment-layout regression for TLS placement.
