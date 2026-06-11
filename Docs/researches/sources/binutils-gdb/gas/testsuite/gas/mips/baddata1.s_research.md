# Research: sources/binutils-gdb/gas/testsuite/gas/mips/baddata1.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/baddata1.s`
Negative/diagnostic data test using `.byte x` and `.byte x+1` for symbol-sized values that obviously exceed one byte. It exists to confirm relocation/value-range diagnostics in data directives.
