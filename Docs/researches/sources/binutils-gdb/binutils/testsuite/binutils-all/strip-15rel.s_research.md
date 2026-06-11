# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/strip-15rel.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/strip-15rel.s`
Purpose: simplest REL fixture whose info field is just `RELOC`. Key symbols/config: `.rel.text` with one nonzero entry and one zero entry, width-selected by `ELF64`. Integration: control case for relocation removal/retention. Risks/study: external `RELOC` definition determines the interesting decoded type.
