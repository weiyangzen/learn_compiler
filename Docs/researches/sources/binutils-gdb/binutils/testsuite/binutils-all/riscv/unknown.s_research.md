# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/riscv/unknown.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/riscv/unknown.s`
Purpose: reserved/custom instruction disassembly fixture. Key symbols/config: one custom-space `.insn r 0x0b...` and one reserved compressed `.insn ca 0x1, 0x27...`, with comments explaining why the chosen encodings are unlikely to clash. Integration: tests how objdump labels unknown or custom RISC-V instructions. Risks/study: the second encoding may age poorly if future compressed extensions claim it.
