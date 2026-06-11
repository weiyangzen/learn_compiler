# Research: sources/binutils-gdb/gas/testsuite/gas/i386/reloc.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/reloc.s`
Exercises immediate relocations through `mov`, `push`, `add`, `imul`, `lcall`, and `pushw`; symbol `foo` is both code label and relocation target; depends on opcode-specific relocation selection by operand width/form; integration role is basic 32-bit relocation coverage; risk is truncation differences between byte/word/long immediate encodings.
