# Research: sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-relax-0.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-relax-0.s`
PIC-enabled function using `.cpload $25`, then `la $2, bar`, and switching to `pic0` at end. This checks interaction between PIC mode, GP setup, and relaxation for a simple return path.
