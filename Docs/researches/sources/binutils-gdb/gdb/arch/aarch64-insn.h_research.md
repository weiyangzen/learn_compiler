# Research: sources/binutils-gdb/gdb/arch/aarch64-insn.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64-insn.h`
- Purpose: shared opcode constants, bitfield macros, operand structs, visitor API, and emit macros for AArch64 instruction manipulation.
- Important symbols: `aarch64_opcodes`, `aarch64_register`, `aarch64_memory_operand`, `aarch64_insn_visitor`, macros like `ENCODE`, `emit_b`, `emit_cb`, `emit_ldr`, `emit_tb`, `IS_BTI`.
- Dependencies/integration: consumed by relocation/jump-pad/prologue-analysis code; relies on debug printing helpers and `CORE_ADDR`.
- Risks: macro-heavy interface has little validation; callers must ensure immediate ranges/alignment (`can_encode_int32`, comments) before emitting.
- Study notes: this header defines the mini-DSL for constructing and classifying AArch64 instructions inside GDB.
