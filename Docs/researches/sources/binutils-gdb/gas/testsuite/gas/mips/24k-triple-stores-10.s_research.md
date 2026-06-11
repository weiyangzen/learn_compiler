# Research: sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-10.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-10.s`
Negative/interruption test for triple-store grouping across section switches. Interleaving `.text` and `.data` should prevent any optimization spanning the boundary; risk is entirely in section-state handling.
