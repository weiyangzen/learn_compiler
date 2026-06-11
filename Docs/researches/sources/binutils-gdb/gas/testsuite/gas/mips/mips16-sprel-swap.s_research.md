# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-sprel-swap.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-sprel-swap.s`
Tests stack-pointer-relative loads/stores followed by `jr $3`, covering `sw/sd/lw/ld` with both `$2` and `$31`. Its role is to exercise any operand swapping or special SP-relative encodings that depend on the stored register.
