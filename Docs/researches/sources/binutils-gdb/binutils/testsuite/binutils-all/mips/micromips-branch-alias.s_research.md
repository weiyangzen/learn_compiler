# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/micromips-branch-alias.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/micromips-branch-alias.s`
Purpose: microMIPS branch-alias disassembly fixture. Key symbols/config: `.set micromips`, `.set mips32r3`, noat/noreorder, then `beq`, `bgez`, `beqzc`, `beqz`, `bnez`, `bgezal`, `bgezals`, followed by aligned zero padding. Integration: checks alias selection in objdump for microMIPS encodings. Risks/study: padding exists specifically so objdump prints non-delay-slot zeros after code.
