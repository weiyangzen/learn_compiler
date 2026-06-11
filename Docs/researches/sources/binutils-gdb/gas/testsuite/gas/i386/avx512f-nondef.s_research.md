# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-nondef.s

Source group: `group-000234-5614dc4f73e0`
Grouped report: `Docs/researches/groups/group-000234-5614dc4f73e0_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-nondef.s`
Purpose: test EVEX encodings where non-default or unusual bit settings matter, especially for objdump/disassembly correctness and operand validation.

Important symbols/configuration: uses ordinary mnemonics for reference, then raw `.insn` and `.byte` to force encodings that normal syntax would not emit or would reject. Comments document the intended unusual state: non-null RC, specific `EVEX.{B,R'}` settings, illegal broadcast on `vpmovdb`, EVEX.z set where it should not be meaningful, missing/invalid gather index/mask setups, and non-zero `EVEX.aaa` on instructions that normally do not use masking.

Dependencies: depends on GAS `.insn` support for explicit EVEX forms and on objdump correctly decoding these non-canonical bytes. It also touches address parsing edge cases, including 16-bit addressing in a gather form.

Integration role: this is a binary-tooling regression source more than a normal syntax test. It forces corner encodings that assembler front-end syntax alone cannot express.

Risks: comments indicate some lines are intentionally impossible in normal syntax, so the file’s meaning depends on detailed EVEX knowledge. Raw bytes are opaque and easier to break during refactors.

Study notes: this is the file to study for EVEX control-bit semantics rather than opcode coverage. The `.insn` directives encode the test intent more directly than the mnemonic text.
