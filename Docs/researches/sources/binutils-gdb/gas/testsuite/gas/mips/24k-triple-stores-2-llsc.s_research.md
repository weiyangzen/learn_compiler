# Research: sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-2-llsc.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-2-llsc.s`
Range-check test specifically for `sc` patterns in triple-store logic. The offsets vary around positive and negative boundaries to probe whether GAS considers them groupable; no runtime meaning beyond hazard/optimizer coverage.
