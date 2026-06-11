# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/mapping_5.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mapping_5.s`
Mixed `.text` payload with `nop`, `.long`, alignment, and `.word`; it likely targets mapping-symbol generation around alignment boundaries. Study note: the aligned trailing word is the interesting bit.
