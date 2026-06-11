# Research: sources/binutils-gdb/gas/config/tc-tilepro.c

Source group: `group-000203-ef17a0915e82`
Grouped report: `Docs/researches/groups/group-000203-ef17a0915e82_research.md`

## `sources/binutils-gdb/gas/config/tc-tilepro.c`

Purpose: TILEPro GAS backend. It closely parallels TILE-Gx but targets TILEPro opcode/relocation sets and always emits 32-bit ELF TILEPro bundles.

- Important symbols/config:
  - Expression operators: `O_lo16`, `O_hi16`, `O_ha16`, GOT/PLT/TLS variants, with dispatch via `special_operator_hash`.
  - Bundle assembly state mirrors TILE-Gx: `inside_bundle`, `current_bundle[]`, `bundle_templates[]`, canonical register enforcement, suspicious-bundle policy.
  - Core routines: `tilepro_parse_name`, `parse_reg_expression`, `parse_operands`, `emit_tilepro_instruction`, `tilepro_flush_bundle`, `md_apply_fix`.
  - Immediate transformation helper `apply_special_operator` implements low/high/adjusted-high 16-bit extraction.

- Dependencies:
  - GAS core plus DWARF support.
  - TILEPro metadata from `elf/tilepro.h` and `opcode/tilepro.h`.
  - Hash tables for opcodes, SPRs, and registers.

- Integration role:
  - Parses singleton instructions or `{ ... }` bundles, chooses compatible X/Y pipelines, injects `fnop`/`nop`, and writes 8-byte emitted bundles as two 32-bit little-endian words.
  - Creates fixups for unresolved immediates and symbolic operators, using operand descriptors in `tc_fix_data` exactly like TILE-Gx.
  - Marks TLS symbols thread-local when TLS relocations are encountered.

- Risks:
  - Same wrapper-expression `X_md` hack as TILE-Gx.
  - Bundle legality and dual-write checks are easy to bypass with `.allow_suspicious_bundles`, so assembler output can intentionally encode architecturally dubious packets.
  - PC-relative relocation retagging in `md_apply_fix` is extensive and table-driven by switch; omissions would silently misencode relocs.
  - `tilepro_cons_fix_new` falls back to generic relocation sizing; misuse of special operators on non-2-byte data only produces diagnostics, not structural prevention.

- Study notes:
  - The code is structurally very similar to `tc-tilegx.c`; differences worth tracking are relocation enums, special operators (`lo16/hi16/ha16` vs `hw*`), and target-format simplifications.
  - `tilepro_flush_bundle` and `emit_tilepro_instruction` are the best entry points for understanding the assembler’s core execution model.
