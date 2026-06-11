# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/unique.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/unique.s`
Purpose: GNU unique-object symbol fixture. Key symbols/config: data symbol `foo` with `.type foo,%gnu_unique_object`. Integration: tests symbol binding/type reporting for GNU unique objects. Risks/study: only one byte of storage; the symbol type is the real payload.
