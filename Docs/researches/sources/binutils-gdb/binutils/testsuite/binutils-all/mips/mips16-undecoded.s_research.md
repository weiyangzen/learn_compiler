# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips16-undecoded.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips16-undecoded.s`
Purpose: large raw-encoding corpus for MIPS16 undecoded or partially decoded instruction forms. Key symbols/config: function `foo`, many normal mnemonic examples immediately followed by `.half` patterns varying low bits across opcode families (`I8`, `SHIFT`, `RR`, `I64`, etc.). Integration: gives objdump exact byte sequences that should print as unknown/reserved or noncanonical forms. Risks/study: comments partition the instruction space; raw patterns intentionally bypass semantic validation.
