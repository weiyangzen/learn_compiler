# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips-branch-alias.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips-branch-alias.s`
Purpose: classic MIPS branch-alias disassembly fixture. Key symbols/config: `.set mips2`, `beq`, `bgez`, `bgezal`, `bltzal`, `beqz`, `bnez`, `beqzl`, `bnezl`, plus aligned zero padding. Integration: checks canonical alias output for branch and branch-likely encodings. Risks/study: no relocation or data complexity; the alias names are the test.
