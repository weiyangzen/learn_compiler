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
