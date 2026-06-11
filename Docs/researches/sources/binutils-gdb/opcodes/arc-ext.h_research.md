# Research: sources/binutils-gdb/opcodes/arc-ext.h

Source group: `group-000536-faa9691368ea`
Grouped report: `Docs/researches/groups/group-000536-faa9691368ea_research.md`

## `sources/binutils-gdb/opcodes/arc-ext.h`
- Purpose: public declaration layer for ARC extension-map support and extension opcode generation.
- Important symbols: enums `ExtOperType` and `ExtReadWrite`; macro `INSERT_XOP`; struct `ExtInstruction` (`extInstruction_t`); API declarations for `build_ARC_extmap`, the lookup helpers, `arcExtMap_insn`, `arcExtMap_genOpcode`, and `dump_ARC_extmap`.
- Configuration: defines `UNMANGLED`, which affects instruction minor-opcode interpretation in `arc-ext.c`; also defines `IGNORE_FIRST_OPD`.
- Dependencies: `opcode/arc.h` for ARC opcode structs, operand/flag array sizes, and ISA constants.
- Integration role: shared contract between ARC extension loader/generator code and ARC disassembler consumers. `INSERT_XOP` is the template used by `arcExtMap_genOpcode` to populate synthetic `struct arc_opcode` rows.
- Risks: compile-time flags like `UNMANGLED` materially change decode behavior. `INSERT_XOP` hard-codes `insn_class = ARITH` and `subclass = NONE` for generated ops, which may be intentionally coarse and could limit richer classification for extension instructions.
- Study notes: this header explains the serialized extension-map concept more directly than the implementation. The distinction between extension records and generated opcode-table entries is the core mental model.
