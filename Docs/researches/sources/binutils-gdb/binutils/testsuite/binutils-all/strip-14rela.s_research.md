# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/strip-14rela.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/strip-14rela.s`
Purpose: RELA version of the previous crafted-info test. Key symbols/config: same `0x000ffff0... + RELOC` info pattern plus explicit addend `1`, under 32/64-bit conditionals. Integration: tests RELA stripping when info and addend are both nontrivial. Risks/study: width-specific encoding details are the main study point.
