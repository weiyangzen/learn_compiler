# Research: sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-4.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-4.s`
Range-after-alignment test mixing `sb` with wider stores (`sh`, `sw`, `sdc1`). Integration role is validating that grouping logic uses aligned coverage width, not just raw offsets; the repeated `break` blocks isolate cases.
