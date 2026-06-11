# Research: sources/binutils-gdb/opcodes/arm-dis.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/arm-dis.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/arm-dis.c/chunk-fc76a89a8e4c-00001-of-00002_research.md` |
| 2 | 262144-397188 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/arm-dis.c/chunk-fc76a89a8e4c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-fc76a89a8e4c-00001-of-00002`

## `sources/binutils-gdb/opcodes/arm-dis.c` (partial chunk 1/2)

**Purpose**
- ARM/libopcodes disassembler backend. This chunk is mostly the decode database plus helper logic for formatting and legality checks across ARM, Thumb, Thumb-2, coprocessor/VFP/NEON, CDE, and MVE.
- The file is clearly table-driven: encodings are matched by `(value, mask)` and rendered through assembler-format mini-languages.

**Important symbols and configuration**
- `struct arm_private_data`: per-disassembly cache for enabled `arm_feature_set`, mapping-symbol tracking, and range state.
- Opcode descriptor types: `opcode32`, `cdeopcode32`, `mopcode32`, `sopcode32`, `opcode16`.
- Major decode tables visible here:
  - `cde_opcodes`
  - `coprocessor_opcodes`
  - `generic_coprocessor_opcodes`
  - `neon_opcodes`
  - `mve_opcodes`
  - `arm_opcodes`
  - `thumb_opcodes`
  - `thumb32_opcodes`
- Global state/config:
  - `vpt_block_state` for MVE predicate blocks
  - IT-state globals: `ifthen_state`, `ifthen_next_state`, `ifthen_address`
  - `regname_selected`, `force_thumb`, `cde_coprocs`
- `regnames[]` is also option metadata. Visible options include register naming schemes, `force-thumb`, `no-force-thumb`, and `coproc<N>=(cde|generic)`.

**Dependencies**
- Uses `disassemble_info` and styled output hooks from `disassemble.h`.
- Architecture gating depends on `opcode/arm.h` feature macros such as `ARM_FEATURE_CORE_HIGH`, `ARM_FEATURE_COPROC`, `ARM_CPU_HAS_FEATURE`.
- Pulls in BFD/ELF/COFF/Mach-O headers; the file itself marks some of this as layering debt (`FIXME`).
- `floatformat.h` is used to decode/render SIMD/VFP floating immediates.

**Integration role**
- This is the ARM decode/print backend for libopcodes-style consumers. The visible code maps raw instruction words to textual assembly, gated by architecture features and mode (`ARM`, `T32`, `ANY`).
- Comments explicitly say several tables are searched linearly and are order-sensitive. Alias handling depends on entry placement, not only masks.

**Key helper logic**
- Bitfield extraction/parsing:
  - `arm_decode_bitfield`
  - `arm_decode_field`
  - `arm_decode_field_multiple`
  - `arm_decode_shift`
- MVE/VPT state machine:
  - `mve_extract_pred_mask`
  - `num_instructions_vpt_block`
  - `mark_inside_vpt_block`, `mark_outside_vpt_block`
  - `update_next_predicate_state`, `update_vpt_block_state`
- MVE classification/guard functions:
  - `is_mve_okay_in_it`
  - `is_v81m_architecture`
  - `is_vpt_instruction`
  - `is_mve_encoding_conflict`
  - `is_mve_undefined`
  - `is_mve_unpredictable`
- MVE render helpers:
  - `print_mve_vld_str_addr`
  - `print_mve_vmov_index`
  - `print_simd_imm8`
  - `print_mve_register_blocks`
  - `print_mve_rounding_mode`
  - `print_mve_vcvt_size`
  - `print_mve_rotate`
  - `print_instruction_predicate`
  - `print_mve_undefined`
  - `print_mve_unpredictable`

**Risks**
- Decoder correctness is fragile because many aliases require exact table order. The comments call this out repeatedly.
- File-scope mutable state (`vpt_block_state`, IT state, `force_thumb`, register-name selection) suggests non-reentrant behavior unless callers serialize access.
- Internal parse helpers call `abort()` on malformed bitfield specs, so bad table edits can become hard crashes.
- MVE legality handling is split across table order, conflict filters, undefined checks, and unpredictable checks; changing one layer without the others is risky.
- This chunk ends mid-`print_mve_size`, so full dispatch flow is not yet visible.

**Study notes**
- Read the `%`-format comment blocks first; the opcode tables are effectively data-driven printer programs.
- For MVE, study entries together with `is_mve_encoding_conflict`, `is_mve_undefined`, and `is_mve_unpredictable`.
- When editing tables, look for “must appear before” comments and sentinel entries; they encode semantic precedence.

### Chunk 2: `chunk-fc76a89a8e4c-00002-of-00002`

## `sources/binutils-gdb/opcodes/arm-dis.c`
Partial view of the back half of the ARM disassembler. This chunk contains most of the formatting/dispatch pipeline that turns raw ARM/Thumb words into styled assembly text.

- **Purpose:** Implements opcode-family-specific printers for coprocessor, generic coprocessor, CDE, NEON, MVE, ARM, Thumb16, and Thumb32 instructions, plus the top-level mode selection in `print_insn`. It also handles data fallback (`print_insn_data`), symbol filtering (`arm_symbol_is_valid`), option parsing (`arm_parse_option`), IT-block tracking, mapping-symbol based code/data detection, and architecture feature selection.
- **Important symbols:** `print_insn_coprocessor_1` is a major template-driven formatter for coprocessor encodings; `print_insn_neon`, `print_insn_mve`, `print_insn_arm`, `print_insn_thumb16`, and `print_insn_thumb32` are the main per-ISA printers; `print_arm_address` centralizes ARM addressing-mode rendering; `mve_shift_insn_p`, `print_mve_shift_n`, and `print_vec_condition` decode MVE-specific immediate/condition fields; `mapping_symbol_for_insn`, `find_ifthen_state`, and `select_arm_features` drive mode/feature inference; `print_insn_big_arm` and `print_insn_little_arm` are the public entry points.
- **Formatting/configuration model:** Multiple printers consume opcode table “assembler” strings with a custom `%` mini-language. `decode_base_style` switches disassembly styling for subranges like mnemonic, register, immediate, comment, or address text. `%{X:...%}` scoped style changes and many `%` directives are hardcoded in large `switch` statements; invalid directives call `abort()`.
- **Dependencies visible in the chunk:** Relies heavily on `struct disassemble_info` callbacks (`read_memory_func`, `print_address_func`, `memory_error_func`, `symbol_at_address_func`, `fprintf_styled_func`), BFD symbol/section types, ELF/COFF/Mach-O symbol flavor checks, opcode tables (`arm_opcodes`, `thumb_opcodes`, `thumb32_opcodes`, `neon_opcodes`, `mve_opcodes`, `coprocessor_opcodes`, `generic_coprocessor_opcodes`, `cde_opcodes`), ARM feature macros/types, floating-point helpers like `floatformat_to_double`, and many helper globals/functions defined elsewhere (`arm_decode_bitfield`, `arm_decode_shift`, `is_v81m_architecture`, `is_mve_encoding_conflict`, VPT/IT state helpers, register-name tables).
- **Integration role:** This is the core dispatch layer between raw object bytes and user-facing disassembly output. `print_insn` decides ARM vs Thumb vs data using ELF mapping symbols, current symbols, endianness, `force_thumb`, and architecture features; then it routes to the appropriate family printer. MVE and NEON are explicitly ordered to avoid decode conflicts, and v8.1-M feature selection forces Thumb mode and enables MVE-related matching.
- **Risks:** The code is highly stateful. Global/static state such as `ifthen_state`, `ifthen_next_state`, `ifthen_address`, `force_thumb`, `cde_coprocs`, VPT tracking, and the `static struct arm_private_data private` in `print_insn` make reentrancy/thread-safety questionable. Many “should never happen” cases use `abort()`, so opcode-table/schema drift can crash the disassembler. Mapping-symbol and backward IT-block scanning are heuristic when symbols are stripped or mixed, so raw binaries can be misclassified as code/data or ARM/Thumb. Several printers mark encodings as “unpredictable” or “undefined” based on bit patterns, so correctness depends on many hand-maintained special cases.
- **Study notes:** Start with `print_insn`; it is the control-flow hub. Then study the `%` assembler-string mini-language shared across `print_insn_coprocessor_1`, `print_insn_neon`, `print_insn_mve`, `print_insn_arm`, `print_insn_thumb16`, and `print_insn_thumb32`. For ARM/Thumb mode inference, focus on `mapping_symbol_for_insn` and `find_ifthen_state`. For ARMv8.1-M behavior, trace `select_arm_features`, `is_v81m_architecture(info)`, and the MVE helpers in this chunk.
