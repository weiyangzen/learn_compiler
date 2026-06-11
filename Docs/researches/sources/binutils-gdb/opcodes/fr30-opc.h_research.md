# Research: sources/binutils-gdb/opcodes/fr30-opc.h

Source group: `group-000544-6fa8ac7e5112`
Grouped report: `Docs/researches/groups/group-000544-6fa8ac7e5112_research.md`

## `sources/binutils-gdb/opcodes/fr30-opc.h`
- Purpose: generated FR30 opcode header shared by assembly/disassembly/build-extract code. It declares the instruction enum, hash override, and the `CGEN_FIELDS` storage layout.
- Important symbols/config: `CGEN_DIS_HASH_SIZE 16` and `CGEN_DIS_HASH(buffer, value) (((unsigned char *) (buffer))[0] >> 4)` override the generic disassembly hash to use the top nibble of the first byte. `MAX_INSNS` is derived from `FR30_INSN_XCHB + 1`.
- Key types: `enum cgen_insn_type` assigns stable numeric IDs to every FR30 instruction, and `struct cgen_fields` provides named storage for all extractable/insertable fields such as registers, immediates, relocs, and reglists.
- Dependencies: paired directly with `fr30-opc.c` and `fr30-ibld.c`; field member names like `f_rel12` and `f_i20_16` are referenced throughout the generated operand switch code.
- Integration role: this is the low-level schema for parsed/extracted instruction state. The `CGEN_INIT_PARSE/INSERT/EXTRACT/PRINT` macros are no-ops here, so FR30 does not inject target-specific per-instruction setup beyond generic CGEN behavior.
- Risks: every field is stored as `long`, so host-width differences matter conceptually even though the generator constrains actual bit widths. Enum order is part of the ABI between table files and switch logic; adding/removing instructions requires regeneration, not hand edits.
- Study notes: if later code refers to `fields->f_*`, this file is the definitive list. The disassembly hash override is small but important because it explains why FR30 lookup starts from the first opcode nibble.
