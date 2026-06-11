# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/hppa/freg.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/hppa/freg.s`
Purpose: HPPA floating-register instruction decode fixture. Key symbols/config: full HPPA procedure boilerplate around `main`, with standout instruction `fmpyfadd,sgl %fr4L,%fr4R,%fr5R,%fr5L`. Integration: tests assembler/disassembler support for complex HPPA FP operand syntax. Risks/study: mostly one-instruction coverage wrapped in required HPPA section/procedure directives.
