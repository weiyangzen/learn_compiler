# Research: sources/binutils-gdb/gas/testsuite/gas/v850/mem.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/v850/mem.s`
Purpose: positive coverage for load/store addressing forms on V850. Important symbols: global `memory`; includes `ld.{b,h,w}`, `st.{b,h,w}`, and EP-relative short forms `sld.*`/`sst.*`. Dependencies/integration: validates displacement parsing, register names like `ep`, and width-specific opcodes. Risks/study: useful operand-syntax map for normal vs short data area accesses.
