# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mixed-micromips.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mixed-micromips.s`
Purpose: mixed-ISA object with one classic MIPS text section and one microMIPS text section. Key symbols/config: `.text.foo` under `.set nomicromips` for `foo`; `.text.bar` under `.set micromips` for `bar`; both call external `baz`; padding sections follow each body. Integration: tests disassembly and symbol-section handling when ISA mode changes between sections. Risks/study: correct mode tracking is the critical tool responsibility.
