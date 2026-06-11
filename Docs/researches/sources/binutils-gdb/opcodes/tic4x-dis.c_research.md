# Research: sources/binutils-gdb/opcodes/tic4x-dis.c

Source group: `group-000578-0b34af8fcf74`
Grouped report: `Docs/researches/groups/group-000578-0b34af8fcf74_research.md`

## `sources/binutils-gdb/opcodes/tic4x-dis.c`
- Purpose: disassembler for TI TMS320C3x/C4x, with CPU-version-aware decoding and pretty-printing.
- Important symbols/configuration: hash sizes `TIC4X_HASH_SIZE`, `TIC4X_SPESOP_SIZE`; global decode state `tic4x_version`, `tic4x_dp`, `optab`, `optab_special`, `registernames`; PC adjustment helper `tic4x_pc_offset`; print helpers for registers, immediates, conditions, indirect/direct/relative addresses; opcode hashing via `tic4x_hash_opcode` and `tic4x_hash_opcode_special`; main decoder `tic4x_disassemble`; public `print_insn_tic4x`.
- Dependencies: `opcode/tic4x.h` for instruction/register/condition/indirect tables and bit-extract macros; `libiberty.h` for `xcalloc`; `disassemble.h`; libc/math.
- Integration role: lazily builds a hashed opcode lookup table per selected machine, tracks `DP` state from certain instructions, and formats operands from a compact argument-string DSL in `tic4x_inst_t`.
- Risks: extensive mutable static state makes the decoder non-reentrant; `optab_special` has fixed capacity 8; direct-address printing depends on previously seen `DP`; float rendering again uses host arithmetic; CPU-version switches invalidate and rebuild caches.
- Study notes: the operand-format mini-language in `tic4x_print_op` is the core abstraction. Special-collision handling exists because the top-bit hash is not always unique enough for full-width matching.
