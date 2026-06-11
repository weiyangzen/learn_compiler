# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mixed-mips16.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mixed-mips16.s`
Purpose: mixed classic MIPS and MIPS16 object. Key symbols/config: `foo` under `.set nomips16`, `bar` under `.set mips16`, both calling `baz`, with padding between sections. Integration: similar to the microMIPS mix but targeted at MIPS16 mode changes. Risks/study: disassemblers must not infer one global ISA mode from the file.
