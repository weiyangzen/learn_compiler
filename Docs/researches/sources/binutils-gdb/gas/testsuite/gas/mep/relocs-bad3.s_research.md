# Research: sources/binutils-gdb/gas/testsuite/gas/mep/relocs-bad3.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mep/relocs-bad3.s`
Negative relocation-expression test from “case 106708”: after label `L1`, it uses `mov $1,((L1 & 0x00007fff) | 0x00008000)`, which should trigger invalid relocation/expression handling. Symbols `main` and `test` are just scaffolding. Integration role is rejecting illegal transformed-symbol expressions rather than plain relocations.
