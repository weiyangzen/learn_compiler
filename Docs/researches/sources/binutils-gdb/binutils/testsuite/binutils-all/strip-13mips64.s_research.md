# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/strip-13mips64.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/strip-13mips64.s`
Purpose: MIPS64-specific RELA payload fixture with placeholder relocation type byte `RELOC`. Key symbols/config: text label `foo`, then `.rela.text` entries assembled from address-sized fields plus explicit type bytes. Integration: used to test stripping or rewriting MIPS64 relocation sections. Risks/study: entry layout is target-specific and partially manual.
