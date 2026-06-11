# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/force_reloc.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/force_reloc.s`
Purpose: verifies relocation generation is forced even for absolute symbols defined with `.set`, especially in PIC mode and GOT-based forms. Important config: `.option pic`, `sym_abs_before` defined before use, `sym_abs_after` after use, and explicit `%got_pcrel_hi/%pcrel_lo`. Integration role is deferred-expression handling and relocation preservation; risk is premature constant folding eliminating needed relocations.
