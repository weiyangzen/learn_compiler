# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-unwind-pc.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-unwind-pc.S`
Purpose: assembly-only unwinding testcase where DWARF CFI intentionally defines a program counter value different from the architectural `x30` contents. Important symbols: `main` with ordinary frame CFI, and `test_func` with two `.cfi_escape` directives that give `x30` a constant value (`0x1234`) and define `pc` via `breg30 0`; the code then copies the original LR to `x0`, writes `x30 = 0x1234`, and returns via `ret x0`. Dependencies: AArch64 assembler and GDB’s DWARF unwinder. Integration role: verifies GDB trusts CFI-driven unwinding for PC/LR instead of naïve instruction interpretation. Risks/study notes: `.cfi_escape` makes the testcase compact but opaque; understanding it requires decoding raw DWARF opcodes.
