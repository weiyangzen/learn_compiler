## `sources/binutils-gdb/opcodes/aarch64-opc.c`

Core AArch64 opcode/operand implementation for GNU `opcodes`: it centralizes operand metadata usage, qualifier resolution, encoding/decoding helpers, assembler-side constraint checking, disassembler operand formatting, architectural feature gating, and verifier hooks. This is a high-impact binary-tooling file because it decides whether textual operands are accepted, how immediates/registers map onto instruction bitfields, and how decoded instructions are rendered back to assembly.

Important symbols and configuration:
- Static string tables for enum-like operand spellings: `aarch64_sve_pattern_array`, `aarch64_sve_prfop_array`, `aarch64_rprfmop_array`, `aarch64_sme_vlxn_array`, `aarch64_brbop_array`.
- Bitfield catalog `aarch64_fields[]`, explicitly required to stay synced with `enum aarch64_field_kind` in the header.
- Operand/qualifier utilities: `aarch64_get_operand_class`, `aarch64_get_operand_name`, `aarch64_get_operand_desc`, `aarch64_get_qualifier_*`, `aarch64_find_best_match`, `match_operands_qualifier`.
- Immediate legality helpers: `aarch64_wide_constant_p`, `aarch64_logical_immediate_p`, `aarch64_shrink_expanded_imm8`, plus the lazily-built `simd_immediates` table via `build_immediate_table()`.
- Constraint engine: `aarch64_match_operands_constraint`, backed by the very large `operand_general_constraint_met_p()` switch over operand classes/types; this is where SVE/SME addressing, reglist, immediate ranges, writeback rules, tied operands, and modifier legality are enforced.
- Disassembly/diagnostic printer: `aarch64_print_operand`, with helpers like `print_register_list`, `print_immediate_offset_address`, `print_register_offset_address`, `print_sme_za_list`; it also computes PC-relative target addresses and emits notes/comments for ambiguous or unpredictable encodings.
- System register/instruction data: `aarch64_sys_regs`, `aarch64_pstatefields`, `aarch64_sys_regs_ic/dc/at/tlbi/plbi/mlbi/...`, along with support predicates like `aarch64_sys_ins_reg_supported_p`.
- Sequence/verifier logic: `verify_constraints`, `verify_mops_pme_sequence`, `verify_ldpsw`, `verify_elem_sd`, `verify_three_different_regs`, `verify_two_diff_regs`. These enforce multi-instruction sequencing such as `movprfx` and MOPS P/M/E flows.
- Feature gating: `aarch64_cpu_supports_inst_p` rejects instructions lacking required architecture features or SME subfeatures.
- Build-time table inclusion: `#include "aarch64-sys-regs.def"` and `#include "aarch64-tbl.h"` pull in generated/maintained instruction metadata and verifier bindings.

Dependencies and integration role:
- Depends directly on `aarch64-opc.h` and transitively on `opcode/aarch64.h` types like `aarch64_inst`, `aarch64_opcode`, `aarch64_opnd_info`, feature sets, operand enums, and error structures.
- Uses `libiberty` allocation helpers (`XCNEWVEC`, `XDELETE`), `opintl.h` for `_()` diagnostics, and standard library services like `qsort`, `bsearch`, `snprintf`, assertions.
- Acts as the implementation side of the opcode library’s AArch64 frontend/backend contract: assemblers call it for validation/encoding decisions, disassemblers call it for operand printing and semantic notes.

Risks and maintenance hot spots:
- Synchronization hazards: `aarch64_fields[]` must match the header enum order; qualifier tables and string arrays must stay aligned with external operand/qualifier enums.
- `operand_general_constraint_met_p()` and `aarch64_print_operand()` are giant switches with many architecture-specific edge cases; they are easy to regress when adding new operand kinds.
- `build_immediate_table()` uses lazy static initialization (`initialized` flag) without visible synchronization; fine for typical single-threaded tool usage, but not obviously thread-safe.
- Many correctness checks rely on `assert`; malformed internal metadata may abort rather than degrade gracefully.
- Optional operand/default suppression and alias printing are subtle, especially for SYS/TLBI/BRB/MOVPRFX/MOPS behavior.
- Verifier sequencing logic is stateful (`aarch64_instr_sequence`) and sensitive to section boundaries (`pc == 0` during decode).

Study notes:
- Read this file in layers: metadata tables, qualifier matching, immediate encodings, general constraint engine, printing, then sequence verifiers.
- For adding an instruction/operand, trace four paths: field mapping, qualifier sequence, constraint validation, and disassembly formatting.
- The file is the semantic bridge between declarative tables (`aarch64-tbl.h`, sys-reg defs) and actual assembler/disassembler behavior.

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
