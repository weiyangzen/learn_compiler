# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/kvx/pcrel_bundle32bits.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/kvx/pcrel_bundle32bits.s`
Purpose: same visible instruction pattern as `pcrel_bundle.s`, presumably for a different KVX mode/word-size test selected by harness. Key symbols/config: identical `pcrel`, `call`, `ld`, `.table`, `bar` layout. Integration: lets the same source pattern be validated under another assembler configuration. Risks/study: nothing in-file distinguishes the mode, so external build flags matter.
