# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-c674x-reloc.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-c674x-reloc.s`
Purpose: broad positive relocation suite for absolute, DPR, GOT, DSBT, symbol-difference, and memory-offset relocations on C674x instructions. Important symbols are `w1`-`w4`, `s0/s1`, externals `ext1`-`ext3`, and relocation operators like `$DSBT_INDEX`, `$GOT`, `$DPR_BYTE/HWORD/WORD`; it spans `adda*`, `addk`, `mvk*`, loads, and stores. Integration role is central relocation encoder coverage; risks are addend divisibility, symbol-difference resolvability, and correct relocation choice per operand width.
