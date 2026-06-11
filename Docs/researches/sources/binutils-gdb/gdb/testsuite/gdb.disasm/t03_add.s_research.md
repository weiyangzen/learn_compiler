# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/t03_add.s

Source group: `group-000380-3976d1b0c5ce`
Grouped report: `Docs/researches/groups/group-000380-3976d1b0c5ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t03_add.s`
- Purpose: exhaustive encoding/disassembly test matrix for H8/300SX `add` instructions over byte, word, and long widths, including register-register, immediate, memory-destination, and memory-memory forms.
- Important symbols/configuration: same minimal test scaffold as the other files: `.h8300sx`, `_start`, `.text`, `.global _start`, and `.note.GNU-stack`. No control flow or data sections are present; the file is purely an instruction catalog.
- Important instruction coverage: `add.b`, `add.w`, `add.l`; immediate widths from short literals (`:3`) up to `:32`; full range of addressing modes seen in the move tests, including absolute, indirect, indexed, and auto-inc/dec; direct register ALU cases like `add.b r3h,r1h`, `add.w r3,r1`, `add.l er3,er1`; plus memory-to-memory arithmetic encodings, which are particularly important for disassembler table correctness.
- Dependencies/integration role: relies on the H8 assembler accepting these extended arithmetic forms and on GDB’s H8 disassembler reproducing them correctly. This is a regression asset for opcode decoding, not a functional arithmetic test.
- Risks: very large combinatorial surface with many near-duplicate lines, so transcription mistakes are hard to spot by inspection; some operands use sign-extended displacements like `0xffff9abc:16`, which are easy places for formatting bugs in disassembly output; because the file mixes operand widths and addressing families, a localized decoder regression can cause many failures at once.
- Study notes: the structure mirrors the ISA: immediate-to-destination first, then register sources, then memory sources, then memory-to-memory combinations, repeated for `.b`, `.w`, and `.l`. Comparing the hex comments across widths is a good way to infer opcode-field reuse and width-specific prefixing.
