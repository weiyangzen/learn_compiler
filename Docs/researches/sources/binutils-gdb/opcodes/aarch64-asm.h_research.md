# Research: sources/binutils-gdb/opcodes/aarch64-asm.h

Source group: `group-000531-1783ae7ceaff`
Grouped report: `Docs/researches/groups/group-000531-1783ae7ceaff_research.md`

## `sources/binutils-gdb/opcodes/aarch64-asm.h`
- Purpose: interface header shared by the handwritten encoder and the generated dispatcher.
- Important symbols: declarations for `aarch64_find_real_opcode`, `aarch64_insert_operand`, and the full set of `aarch64_ins_*` operand inserters via `AARCH64_DECL_OPD_INSERTER`.
- Dependencies/integration: includes `aarch64-opc.h`; consumed by both `aarch64-asm.c` and `aarch64-asm-2.c` so the generated switch layer can call handwritten helpers with a stable signature.
- Risks/study notes: declaration drift would break the generated/manual split immediately; this header is effectively the contract boundary between generated opcode tables and handwritten encoding logic.
