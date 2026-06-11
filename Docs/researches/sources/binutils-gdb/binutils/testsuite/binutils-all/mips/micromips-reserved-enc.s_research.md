# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/micromips-reserved-enc.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/micromips-reserved-enc.s`
Purpose: reserved-encoding microMIPS fixture. Key symbols/config: `.module mips64r3`, `.module micromips`, raw halfwords under `.insn`, plus aligned padding. Integration: tests how disassemblers present reserved or unknown encodings. Risks/study: raw encodings bypass mnemonic validation.
