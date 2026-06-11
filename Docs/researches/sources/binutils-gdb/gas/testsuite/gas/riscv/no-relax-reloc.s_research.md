# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-reloc.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-reloc.s`
Purpose: relocation-emission smoke test with relaxation disabled. It covers `%hi/%lo`, `%pcrel_hi/%pcrel_lo`, `%got_pcrel_hi`, and `call` in one file. Integration role is ensuring non-relaxed assembly still emits the expected relocation forms rather than macro-relaxed alternatives; risk is assembler prematurely optimizing sequences.
