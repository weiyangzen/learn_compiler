# Research: sources/binutils-gdb/opcodes/aarch64-dis.h

Source group: `group-000532-1dc92facfdbb`
Grouped report: `Docs/researches/groups/group-000532-1dc92facfdbb_research.md`

## `sources/binutils-gdb/opcodes/aarch64-dis.h`
- Purpose: shared interface header for the handwritten disassembler logic in `aarch64-dis.c` and the generated lookup/dispatch code in `aarch64-dis-2.c`.
- Important symbols/configuration: declares opcode lookup/iteration APIs (`aarch64_opcode_lookup`, `aarch64_find_next_opcode`, `aarch64_find_alias_opcode`, `aarch64_find_next_alias_opcode`), the generic extractor dispatcher `aarch64_extract_operand`, and the full list of `aarch64_ext_*` operand extractor prototypes via `AARCH64_DECL_OPD_EXTRACTOR`.
- Dependencies: includes `aarch64-opc.h` for operand/opcode types and uses `bool`, `uint32_t`, `aarch64_inst`, `aarch64_operand`, and `aarch64_operand_error` as the shared ABI between generated and manual code.
- Integration role: this file is the contract layer. Generated switches call the declared extractors by name, and manual decode code calls the generated lookup functions declared here.
- Risks: the extractor declaration list must stay synchronized with both the operand metadata table and the actual implementations in `aarch64-dis.c`. Any rename/add/remove mismatch breaks generated dispatch at compile time.
- Study notes: use this file as an index of supported extractor families. It is especially useful for matching operand kinds in generated operand tables to the concrete decode routines in `aarch64-dis.c`.
