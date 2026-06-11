# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-abi32-pic.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-abi32-pic.s`
Purpose: annotated ABI32 PIC macro-expansion test covering `cpload/cprestore/cpadd`, `la`, `j/jal`, `lw/ld/sw/sd`, unaligned helpers, `li.d`, `seq/sne`, and `move`. Important symbols are `shared` in `.sdata`, `unshared` in `.data`, and `end`; the inline comments define the expected expansion sequence, so risk centers on GP/GOT relocation choice and PIC call-sequence correctness.
