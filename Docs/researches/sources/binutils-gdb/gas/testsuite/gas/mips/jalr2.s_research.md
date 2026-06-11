# Research: sources/binutils-gdb/gas/testsuite/gas/mips/jalr2.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/jalr2.s`
Call relocation test where `jal` targets local/global symbols with addends (`+12`) inside a function with `.cprestore`. It checks how GAS handles nonzero call addends for local and external-like symbols.
