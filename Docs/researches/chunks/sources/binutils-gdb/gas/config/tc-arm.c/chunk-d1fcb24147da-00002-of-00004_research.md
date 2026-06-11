## `sources/binutils-gdb/gas/config/tc-arm.c`

- **Purpose:** This chunk is the core ARM-family instruction encoder layer for GAS. It takes parsed operands already stored in the global `inst` object and turns them into final ARM/Thumb/VFP/NEON/MVE instruction bit patterns, relocations, warnings, and architectural validity checks.

- **Important symbols and configuration:**
  - `inst`: central mutable assembly state; fields like `instruction`, `operands[]`, `relocs[]`, `error`, `is_neon`, and predication metadata are rewritten throughout.
  - CPU/mode gates: `selected_cpu`, `cpu_variant`, `thumb_mode`, `unified_syntax`, `warn_on_deprecated`.
  - Validation helpers/macros: `constraint(...)`, `reject_bad_reg`, `as_warn`, `as_tsktsk`, `first_error`.
  - ARM/Thumb encoding helpers: `encode_arm_addr_mode_*`, `encode_arm_cp_address`, `encode_arm_shifter_operand`, `encode_arm_shift`, `encode_branch`, `encode_thumb32_shifted_operand`, `encode_thumb32_addr_mode`, `encode_thumb2_multi`.
  - Relocation wiring is explicit and instruction-specific, e.g. `BFD_RELOC_ARM_T32_IMMEDIATE`, `BFD_RELOC_THUMB_PCREL_BRANCH*`, `BFD_RELOC_ARM_MOVW/MOVT`, `BFD_RELOC_ARM_SWI/HVC/SMC`.

- **Major functional areas visible in this chunk:**
  - ARM encoders for classic instructions: `do_mov`, `do_mov16`, `do_mrs/msr`, `do_mul/mull`, `do_pld/pli`, `do_push_pop`, `do_strex/strexd/stlex`, `do_sxt*`, saturation ops, endian ops, system ops.
  - VFP scalar encoders: `do_vfp_sp_*`, `do_vfp_dp_*`, load/store helpers, conversion helpers like `vfp_conv`.
  - Legacy ISA support: iWMMXt (`do_iwmmxt_*`) and XScale (`do_xsc_*`) encoders.
  - Thumb/Thumb-2 encoding framework:
    - `T16_32_TAB`, `thumb_op16[]`, `thumb_op32[]` define mnemonic-to-16b/32b opcode mappings.
    - `do_t_*` functions choose narrow vs wide encodings, set relaxations, and translate pseudo-forms.
    - Addressing and multi-register handling are centralized in `encode_thumb32_addr_mode` and `encode_thumb2_multi`.
  - Armv8.1-M / low-overhead loop support: `do_t_branch_future`, `v8_1_loop_reloc`, `do_t_loloop`.
  - NEON/MVE/VFP shared type system:
    - `NEON_ENC_TAB` maps overloaded mnemonic families to integer/float/scalar encodings.
    - `NEON_SHAPE_DEF`, `enum neon_shape`, `neon_shape_tab[]` define operand shape classes.
    - `enum neon_type_mask`, `neon_check_type`, `neon_select_shape`, `type_chk_of_el_type`, `modify_types_allowed` implement type inference/validation.
    - Shared fixup/availability helpers: `neon_dp_fixup`, `vfp_or_neon_is_neon`, `check_simd_pred_availability`.
  - MVE-specific encoders: many `do_mve_*` functions implement vector predication, tail predication, MVE load/store forms, scalar-register/vector-register hybrids, and Armv8.1-M condition handling.

- **Dependencies and integration role:**
  - This code assumes parsing is already done elsewhere; it consumes normalized operand flags like `isreg`, `isvec`, `isscalar`, `immisreg`, `preind`, `postind`, `writeback`, `shifted`.
  - It is tightly coupled to GAS relocation machinery and architecture feature tables/macros (`ARM_CPU_HAS_FEATURE`, `mark_feature_used`, feature constants like `mve_ext`, `fpu_vfp_ext_v1xd`, `arm_ext_v8_1m_main`).
  - It also manages predication state via `set_pred_insn_type`, `set_pred_insn_type_last`, `now_pred`, `inst.pred_insn_type`, which means encoding decisions affect later instruction legality inside IT/VPT blocks.

- **Risks / tricky behavior:**
  - Highly stateful: many handlers rewrite operands in-place, swap operands, or reinterpret mnemonics as aliases/pseudo-ops (`pkhtb`, `movs pc,lr`, `rsb #0 -> neg`, narrow/wide relaxation paths).
  - Narrow vs wide Thumb selection is spread across many conditions and depends on `unified_syntax`, IT-block state, relocation kind, register class, and explicit width suffixes.
  - Feature gating is subtle; many encoders allow syntax but warn about UNPREDICTABLE behavior rather than rejecting it.
  - NEON/MVE/VFP overlap is especially fragile: the same mnemonic family may dispatch differently based on operand shapes/types and predication state.
  - Type inference for NEON/MVE is nontrivial and can fail because of mixed mnemonic suffixes vs operand suffixes, optional operands, or inferred key types.

- **Study notes:**
  - Read this chunk in layers: Thumb dispatch tables and `do_t_*` helpers first, then the NEON shape/type system (`neon_select_shape`, `neon_check_type`), then MVE encoders.
  - Track how `inst.relocs[0].type` changes; reloc selection is often the real semantic output.
  - For debugging wrong encodings, inspect: operand normalization, feature bits, predication state, then the specific `do_*` encoder.
  - The NEON/MVE section is effectively a mini typechecker plus encoder DSL embedded in C; understanding `shape` and `type mask` logic is necessary before the later SIMD handlers make sense.
