# Research: sources/binutils-gdb/include/opcode/arc.h

Source group: `group-000484-99ec7bd1a03b`
Grouped report: `Docs/researches/groups/group-000484-99ec7bd1a03b_research.md`

## `sources/binutils-gdb/include/opcode/arc.h`
- Purpose: central ARC opcode metadata API for GAS/GDB/binutils. It defines instruction classes, operand/flag schemas, pseudo-instruction mappings, AUX registers, relax opcodes, and encoding helper macros.
- Important symbols: `struct arc_opcode`, `struct arc_operand`, `struct arc_flag_operand`, `struct arc_pseudo_insn`, `struct arc_aux_reg`; CPU masks like `ARC_OPCODE_ARC600`/`ARC_OPCODE_ARCV2`; operand flags like `ARC_OPERAND_LIMM`, `ARC_OPERAND_PCREL`; encoding macros like `INSN3OP_*`, `MINSN3OP_*`.
- Dependencies/configuration: uses `bool` and `size_t` but does not include their headers here, so inclusion order matters. Many `extern` tables (`arc_opcodes`, `arc_operands`, flag arrays, pseudo tables) are defined elsewhere and this header is purely schema plus constants.
- Integration role: shared contract between assembler/disassembler and debugger. The `insert`/`extract` function pointers make operand behavior table-driven, while pseudo-insn and relocation-equivalence tables let assembly syntax diverge from raw encodings without changing core decode logic.
- Risks: heavy macro surface makes correctness sensitive to local naming and context. `ARC_OPERAND_IS_FAKE(op)` actually references `operand->flags`, so it assumes a local variable named `operand`; that is brittle. Large bitmask enums/subclass flags also invite accidental overlap or stale feature gating if external tables drift.
- Study notes: read this with the ARC opcode-table implementation beside it; the header alone gives the data model, not concrete operand indices or flag codes. The `arg_32bit_*` and `flags_*` extern arrays are effectively reusable operand/flag templates for extension instruction definitions.
