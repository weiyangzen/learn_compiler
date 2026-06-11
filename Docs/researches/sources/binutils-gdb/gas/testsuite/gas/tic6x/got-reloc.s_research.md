# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/got-reloc.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/got-reloc.s`
Purpose: verifies GOT/DPR-GOT relocations are produced without embedded addends in the relocation entries. Symbols `.LC0/.LC1` in a mergeable string section are referenced from `f` via `ldw`, `mvkl`, and `mvkh`. Integration role is ABI relocation encoding coverage; risk is accidental relaxation or folding of addends into relocation records.
