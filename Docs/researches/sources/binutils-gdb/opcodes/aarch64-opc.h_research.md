# Research: sources/binutils-gdb/opcodes/aarch64-opc.h

Source group: `group-000533-efeca465b864`
Grouped report: `Docs/researches/groups/group-000533-efeca465b864_research.md`

## `sources/binutils-gdb/opcodes/aarch64-opc.h`

Primary public/internal header for AArch64 opcode support. It defines the bitfield model, operand metadata structures, operand/system-register flag layout, inline field extraction/insertion helpers, qualifier/constraint APIs, and operand-selection heuristics used during encoding/decoding. In practice, this is the compact contract that `aarch64-opc.c`, `aarch64-opc-2.c`, and table-driven opcode code share.

Important symbols and configuration:
- `enum aarch64_field_kind`: canonical identifiers for all named encoding fields; comment requires alphabetical sorting and synchronization with `aarch64_fields[]` in the `.c` file.
- `struct aarch64_field` plus macros `AARCH64_FIELD`, `AARCH64_FIELD_CONST`, `AARCH64_FIELD_NIL`: abstract a field either as a real instruction bit slice or as a constant bit pattern, which lets operand descriptions encode structural constraints.
- `struct aarch64_operand`: per-operand metadata with class, debug name, flags, up to 5 referenced fields, and a description string.
- Operand flags:
  - Encoding/decoding behavior: `OPD_F_HAS_INSERTER`, `OPD_F_HAS_EXTRACTOR`, `OPD_F_SEXT`, `OPD_F_SHIFT_BY_{2,3,4}`, `OPD_F_UNSIGNED`.
  - Register semantics: `OPD_F_MAYBE_SP`, `OPD_F_NO_ZR`.
  - Embedded operand-specific data: `OPD_F_OD_MASK` / `OPD_F_OD_LSB`.
- System-register flags/macros:
  - Access/alias/deprecation markers such as `F_DEPRECATED`, `F_HASXT`, `F_REG_READ`, `F_REG_WRITE`, `F_REG_ALIAS`, `F_REG_128`, `F_TLBID_XT`.
  - PSTATE/CRm encoders: `PSTATE_ENCODE_CRM`, `PSTATE_ENCODE_CRM_IMM`, `PSTATE_ENCODE_CRM_AND_IMM`, `F_REG_MAX_VALUE`, `F_GET_REG_MAX_VALUE`.
- Inline metadata helpers: `operand_has_inserter`, `operand_need_sign_extension`, `operand_need_unsigned_offset`, `operand_maybe_stack_pointer`, `get_operand_specific_data`, `get_operand_field_width`, `get_operand_fields_width`, `get_operand_from_code`.
- Field manipulation helpers: `gen_mask`, `gen_sub_field`, `insert_field[_2]`, `extract_field[_2]`, `extract_fields`.
- Operand-selection heuristics for shared encoding bits: `select_operand_for_sf_field_coding`, `select_operand_for_fptype_field_coding`, `select_operand_for_scalar_size_field_coding`, and declaration of `aarch64_select_operand_for_sizeq_field_coding`.
- Constraint/qualifier API declarations: `aarch64_match_operands_constraint`, `aarch64_find_best_match`, `aarch64_get_qualifier_*`, `reset_operand_qualifier`.
- Misc helpers: `copy_operand_info`, `get_logsz`.

Dependencies and integration role:
- Includes `opcode/aarch64.h`, so it depends on externally defined enums/types for opcodes, operand classes, qualifiers, instructions, errors, and feature sets.
- Exposes extern tables `aarch64_fields[]` and `aarch64_operands[]`, making the header the schema for the runtime metadata populated elsewhere.
- Serves both table-driven encoding logic and handwritten helpers; the inline functions are performance-sensitive glue for assemblers/disassemblers.

Risks and maintenance hot spots:
- The enum/table sync requirement is critical: any reorder/addition in `enum aarch64_field_kind` without updating `aarch64_fields[]` will silently corrupt field interpretation.
- Bitfield helpers assume widths under 32 bits and rely on assertions; misuse from metadata can become hard failures.
- `get_operand_fields_width()` assumes every operand field list is valid and non-empty.
- `get_logsz()` is intentionally tiny and assertion-based; only powers-of-two sizes up to 16 are valid.

Study notes:
- Treat this header as the formal encoding schema: operand definitions point to field sequences, flags annotate transform rules, and the inline helpers are the low-level primitives all higher-level validation/printing code builds on.
- When debugging a new operand kind, start from its `aarch64_operand.fields[]`/flags in this model before reading the larger switch logic in `aarch64-opc.c`.
