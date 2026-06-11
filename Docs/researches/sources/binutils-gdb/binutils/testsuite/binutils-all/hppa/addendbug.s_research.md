# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/hppa/addendbug.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/hppa/addendbug.s`
Purpose: HPPA-specific relocation/addend regression fixture. Key symbols/config: HPPA spaces/subspaces, imports `$global$` and `$$dyncall`, exported procedure `initialize_char_syntax`, and common symbol `is_idchar`; instruction `addil L'is_idchar-$global$-32,%r27` is the key relocation site. Integration: exercises HPPA assembler/linker handling of label-difference addends. Risks/study: highly target-specific syntax; the relocation expression is the core test, not the function body.
