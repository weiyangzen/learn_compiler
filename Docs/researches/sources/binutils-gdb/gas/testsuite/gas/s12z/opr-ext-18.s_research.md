# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/opr-ext-18.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-ext-18.s`
Purpose: positive coverage for 18-bit extended OPR addressing. Symbols/config: comments say it should encode to four bytes; two `sub` instructions at `0x2abcd`/`0x1feed`. Dependencies/integration: address-range-based encoding selection. Risks/study: size/encoding regression rather than syntax breadth.
