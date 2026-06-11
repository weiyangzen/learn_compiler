# Research: sources/binutils-gdb/gas/testsuite/gas/mips/branch-misc-5.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-misc-5.s`
Branch-to-undefined and cross-section-local-symbol test. `b .Ldata` targets a defined local symbol in `.data`, while `x2` is undefined; the file is about relocation classification, not execution.
