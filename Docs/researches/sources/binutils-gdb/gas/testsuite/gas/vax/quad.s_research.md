# Research: sources/binutils-gdb/gas/testsuite/gas/vax/quad.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/vax/quad.s`
Purpose: immediate quadword encoding test, likely for a.out-style register naming. Important symbols: `movq $0xaabbccdd12345678,r0`, `.p2align 2`. Dependencies/integration: checks 64-bit immediate parsing and encoding in VAX syntax without `%` registers. Risks/study: tiny but useful to compare with ELF syntax variant.
