# Research: sources/binutils-gdb/gas/testsuite/gas/mips/eva.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/eva.s`
Very large Extended Virtual Addressing coverage file for loads/stores, cache/pref EVA forms, and R6 `llwpe/scwpe`, spanning many immediate ranges, symbolic operands, registerless forms, and legacy `lwle/lwre/swle/swre` guarded by `ifndef r6`. Integration role is operand-range validation and relocation parsing for EVA-specific opcodes; study note is that the matrix is systematic, so failures are usually range-rule or syntax-table issues.
