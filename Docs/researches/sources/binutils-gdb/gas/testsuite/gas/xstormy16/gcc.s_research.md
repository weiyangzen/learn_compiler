# Research: sources/binutils-gdb/gas/testsuite/gas/xstormy16/gcc.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/gcc.s`
Purpose: small syntax/relocation test matching GCC-emitted patterns. Important symbols: `mov.w r0,#-1`, `#0xFFFF`, `add r0,#some_external_symbol`, `mov.w r0,#some_external_symbol`. Dependencies/integration: validates assembler compatibility with compiler output and external-symbol immediates. Risks/study: especially relevant for sign/unsigned immediate equivalence and symbol-immediate relocation forms.
