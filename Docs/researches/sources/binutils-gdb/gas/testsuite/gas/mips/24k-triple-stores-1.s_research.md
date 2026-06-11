# Research: sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-1.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-1.s`
Positive-pattern MIPS 24K “triple store” optimization corpus covering byte/half/word, FP/coproc stores, and macro-expanded store forms, gated partly by `r6`. It exists to drive GAS/objdump behavior around store grouping/optimization windows; study note is that spacing/alignment padding is included to stabilize disassembly output.
