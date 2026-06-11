# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips-ase-2.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips-ase-2.s`
Purpose: variant of the ASE test that enables MDMX via `.module` instead of `.set`. Key symbols/config: same instructions as `mips-ase-1.s`, but `.module mdmx` is the key change. Integration: compares module-level vs set-level feature selection. Risks/study: useful for parser coverage of two configuration paths yielding the same opcodes.
