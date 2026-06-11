# Research: sources/binutils-gdb/gdb/disasm-flags.h

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/disasm-flags.h`
Purpose: declares bitflags controlling GDB disassembly output/behavior. Important symbols are `enum gdb_disassembly_flag` entries like `DISASSEMBLY_RAW_INSN`, `DISASSEMBLY_FILENAME`, `DISASSEMBLY_SOURCE`, `DISASSEMBLY_SPECULATIVE`, and `DISASSEMBLY_OMIT_AUX_INSN`, plus `DEF_ENUM_FLAGS_TYPE` to build the bitset typedef. Dependencies are only enum-flags support. Integration role: shared option vocabulary for disassembly code paths and callers. Risk/study note: one flag is explicitly named `DISASSEMBLY_SOURCE_DEPRECATED`, signaling API transition baggage.
