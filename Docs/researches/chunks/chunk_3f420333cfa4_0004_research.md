# Chunk Research: chunk_3f420333cfa4_0004

Source path: `sources/gcc/gcc/config/rs6000/rs6000.cc`  
Line range: 26647-29381

## Scope

This chunk is the tail of the PowerPC/RS6000 backend implementation file. It starts inside the end of a preceding predicate, then covers prefixed-instruction recognition and final assembly prefix emission, PC-relative optimization relocation output, 476 link-stack thunk emission, prologue hard-register setup, logical and multi-register RTL splitters, Power8 fusion load support, atomic floating-point environment expansion, several target hooks, assembler-name mangling for function multiversioning and IEEE long double builtins, vector constant classification for Power10 constant-loading instructions, invalid opaque MMA type diagnostics, and final target object setup.

## APIs and Entry Points

- `pcrel_opt_valid_mem_p (rtx reg, machine_mode mode, rtx mem) -> bool`
  - Returns whether a register/mode memory access uses a non-prefixed D, DS, or DQ form address suitable for the PC-relative external-address optimization.
  - Rejects register/mode combinations that require indexed-only form.

- `reg_to_non_prefixed (rtx reg, machine_mode mode) -> enum non_prefixed_form`
  - Maps a hard register class and mode to the expected non-prefixed memory instruction form: `NON_PREFIXED_D`, `NON_PREFIXED_DS`, `NON_PREFIXED_DQ`, `NON_PREFIXED_X`, or default.
  - Encodes FPR, Altivec, GPR, Power9 vector, VSX, 64-bit, vector, IEEE 128-bit, and 128-bit integer constraints.

- `prefixed_load_p (rtx_insn *insn) -> bool`
  - Attribute predicate for whether a recognized load instruction must be emitted as prefixed.
  - Validates operand shape, excludes indexed/update forms, special-cases sign-extending `lwa`, and handles `lfs`-style patterns that otherwise look indexed-only.

- `prefixed_store_p (rtx_insn *insn) -> bool`
  - Store-side attribute predicate mirroring `prefixed_load_p`.
  - Validates operand shape, excludes indexed/update forms, and applies the `lfs/stfs` parallel-pattern exception.

- `prefixed_paddi_p (rtx_insn *insn) -> bool`
  - Detects prefixed immediate add/load-immediate instructions and PC-relative address loads.
  - Accepts large constants satisfying `eI` but not normal `I` or `L`; also accepts `PLUS` with such a constant and PC-relative symbolic addresses when `TARGET_PCREL` is active.

- `rs6000_final_prescan_insn (rtx_insn *insn, rtx [], int) -> void`
  - Implements final prescan tracking for whether the next assembler opcode should receive a leading `p`.

- `rs6000_asm_output_opcode (FILE *stream) -> void`
  - Emits the pending `p` prefix before an opcode and clears the one-shot state.

- `output_pcrel_opt_reloc (rtx label_num) -> void`
  - Emits a `.reloc` directive tying a following instruction to an earlier PC-relative address-load label for `R_PPC64_PCREL_OPT`.

- `rs6000_adjust_insn_length (rtx_insn *insn, int length) -> int`
  - Adjusts final instruction length for prefixed instructions using the `max_prefixed_insns` attribute and the 64-byte boundary rule.

- `get_ppc476_thunk_name (char name[32]) -> void`
  - Produces the symbol name used for the 476 link-stack thunk.

- `rs6000_code_end () -> void`
  - File-local code-end hook that emits the 476 link-stack thunk when `TARGET_LINK_STACK` is active.

- `rs6000_set_up_by_prologue (hard_reg_set_container *set) -> void`
  - Adds or removes hard registers considered set up by the prologue.

- `rs6000_split_logical (rtx operands[3], enum rtx_code code, bool complement_final_p, bool complement_op1_p, bool complement_op2_p) -> void`
  - Splits multi-register logical operations into per-register operations.
  - Uses the specialized `DImode` 32-bit path before register allocation; otherwise requires `reload_completed`.

- `rs6000_split_multireg_move (rtx dst, rtx src) -> void`
  - Emits component moves for multi-register moves, including decimal floating-point register pairs, MMA `OOmode`/`XOmode`, memory update forms, destructive register overlap, and accumulator prime/deprime sequences.

- `fusion_gpr_load_p (rtx addis_reg, rtx addis_value, rtx target, rtx mem) -> bool`
  - Peephole2 predicate deciding whether an `addis` plus GPR load can be fused.

- `expand_fusion_gpr_load (rtx *operands) -> void`
  - Rewrites a fusion candidate into an `UNSPEC_FUSION_GPR` load and emits a post-load sign extension when needed.

- `emit_fusion_addis (rtx target, rtx addis_value) -> void`
  - Emits the first assembly instruction in a fusion sequence, handling constants, `PLUS`, `HIGH`, TOC-relative forms, ELF/XCOFF syntax, and 32-bit ELF constants.

- `emit_fusion_gpr_load (rtx target, rtx mem) -> const char *`
  - Emits both instructions for a fused GPR load directly through `output_asm_insn` and returns an empty template.

- `rs6000_atomic_assign_expand_fenv (tree *hold, tree *clear, tree *update) -> void`
  - Implements `TARGET_ATOMIC_ASSIGN_EXPAND_FENV`.
  - Uses glibc helper calls when hard float is unavailable and configured, otherwise builds trees around `mffs`/`mtfsf` builtins.

- `rs6000_generate_float2_double_code`, `rs6000_generate_float2_code`, `rs6000_generate_vsigned2_code`
  - Emit VSX permutation/conversion/merge sequences for two-source vector conversions into `V4SFmode` or `V4SImode`.

- Target hook implementations in this chunk:
  - `rs6000_optab_supported_p`
  - `rs6000_constant_alignment`
  - `rs6000_starting_frame_offset`
  - `rs6000_mangle_decl_assembler_name`
  - `rs6000_predict_doloop_p`
  - `rs6000_preferred_doloop_mode`
  - `rs6000_cannot_substitute_mem_equiv_p`
  - `rs6000_invalid_conversion`
  - `rs6000_gen_pic_addr_diff_vec`

- Constant and instruction helpers:
  - `rs6000_const_f32_to_i32`
  - `rs6000_emit_xxspltidp_v2df`
  - `rs6000_output_addr_vec_elt`
  - `vec_const_128bit_to_bytes`
  - `constant_generates_lxvkq`
  - `constant_generates_xxspltiw`
  - `constant_generates_xxspltidp`

- `rs6000_opaque_type_invalid_use_p (gimple *stmt) -> bool`
  - Emits errors for unexpected `__vector_quad` or `__vector_pair` use when MMA is not enabled.

- Final declarations:
  - `TARGET_DOCUMENTATION_NAME` is set to `"PowerPC"`.
  - `struct gcc_target targetm = TARGET_INITIALIZER;`
  - Includes generated GC metadata header `gt-rs6000.h`.

## Control Flow

- Lines 26647-26656 close a preceding `switch`/predicate from the previous chunk. This chunk only shows trailing `return true`, default `return false`, and final `return false`; the function name and full decision tree are outside the range.

- `pcrel_opt_valid_mem_p`:
  - Calls `reg_to_non_prefixed` to infer the non-prefixed load/store form for the register and requested mode.
  - Rejects `NON_PREFIXED_X`, because indexed-only instructions are not optimizable by PC-relative optimization.
  - Converts the memory address to an instruction form via `address_to_insn_form`.
  - Accepts base-register, D, DS, and DQ forms.

- `is_lfs_stfs_insn`:
  - Accepts only a `PARALLEL` with exactly a `SET` and a `CLOBBER`.
  - For `stfs`, requires `UNSPEC_SI_FROM_SF`, `MEM:SImode` destination, and `SCRATCH:V4SFmode`.
  - For `lfs`, requires `UNSPEC_SF_FROM_SI`, `REG:SFmode` destination, and `SCRATCH:DImode`.
  - Returns false for all other shapes.

- `reg_to_non_prefixed`:
  - Non-registers, subregisters not backed by hard registers, and pseudos fall back to default.
  - FPRs use D-form for scalar `SFmode`, 8-byte modes, and two-register float128; sub-8-byte FPR modes are indexed-only; vector/aligned/128-bit modes are DQ only with Power9 vector support.
  - Altivec registers are indexed-only before Power9 vector; with Power9 vector, scalar/8-byte/float128 modes use DS, sub-8-byte modes remain indexed-only, and vector/aligned/128-bit modes use DQ.
  - GPR-like accesses use DS for 64-bit-or-larger values on 64-bit targets and D otherwise.

- `prefixed_load_p` and `prefixed_store_p`:
  - Run instruction recognition and reject malformed operand counts, non-register operands, non-memory operands, indexed instructions, and update-form instructions.
  - Load path computes `NON_PREFIXED_DS` for sign-extending `SImode` memory into a `DImode` register, matching `lwa`; otherwise it delegates to `reg_to_non_prefixed`.
  - Both load and store pass the memory address through `address_is_prefixed`, with a default-form escape hatch for `lfs/stfs` parallel patterns when `reg_to_non_prefixed` says indexed-only.

- `prefixed_paddi_p`:
  - Requires a single set to a register/subregister.
  - For integer constants, returns true only for values requiring prefixed immediate encoding.
  - For `PLUS`, applies the same immediate test to operand 1.
  - For symbolic or `CONST` PC-relative address loads, requires `TARGET_PCREL`, `Pmode`, and a local or external PC-relative instruction form.

- Final assembly prefix state:
  - `rs6000_final_prescan_insn` sets file-static `prepend_p_to_next_insn` when the current instruction is maybe-prefixed and actually prefixed.
  - `rs6000_asm_output_opcode` consumes that flag by printing `p` and clearing it, preventing later lines in an output sequence from being incorrectly prefixed.

- `rs6000_adjust_insn_length`:
  - Applies only to prefixed non-jump insns under `TARGET_PREFIXED`.
  - Excludes `USE` and `CLOBBER` patterns.
  - Adds `4 * (num_prefixed + 1)` to account for prefixed-instruction expansion and the conservative boundary padding model.

- 476 thunk emission:
  - `get_ppc476_thunk_name` chooses a global hidden linkonce thunk name if supported, otherwise an internal label.
  - `rs6000_code_end` exits unless `TARGET_LINK_STACK` is set.
  - Builds a synthetic `FUNCTION_DECL`, emits weak/comdat/hidden metadata when available, switches to the appropriate section, emits function start/end records, writes a `blr`, resets instruction lengths, frees `cfun`, and restores global function state.

- Logical splitters:
  - `rs6000_split_logical_inner` performs small constant optimizations: `AND 0`, `AND -1`, and `IOR/XOR 0` become zero or moves; plain `SImode` `AND` emits `gen_andsi3`.
  - It wraps operands/final result in `NOT` as requested, canonicalizes one-sided complementing by swapping operands, and emits a `SET`.
  - `rs6000_split_logical_di` splits 32-bit-target `DImode` logical operations into high/low `SImode` operations, sign-extends 32-bit constants, forces unsupported `AND` constants into registers, and splits large `IOR/XOR` constants into high-16/low-16 operations through a temporary.
  - `rs6000_split_logical` delegates to the DI helper before reload on 32-bit targets, otherwise iterates over hard-register chunks using `simplify_subreg`.

- `rs6000_split_multireg_move`:
  - Computes the component register mode from the destination/source hard register class and original mode.
  - Special-cases `XOmode` MMA memory operations to move paired vectors in `OOmode`; `OOmode`/`XOmode` otherwise split to `V1TImode`.
  - Handles little-endian decimal floating-point FPR pairs by manually reversing register order.
  - For `OOmode`/`XOmode` memory stores and loads, reverses memory/register order on little endian, uses `adjust_address`, and inserts MMA accumulator `xxmfacc`/`xxmtacc` around `XOmode` FPR accesses.
  - For `UNSPEC_VSX_ASSEMBLE` or `UNSPECV_MMA_ASSEMBLE`, builds constituent register loads, optionally collapsing adjacent memory locations into `OOmode` loads, then primes accumulators for `XOmode`.
  - For overlapping register-to-register moves where source starts below destination, copies backward to avoid clobbering source registers.
  - For memory-to-register moves, normalizes pre-increment/decrement, non-offsettable, and pre-modify addresses; may use update loads; tracks a destination register that aliases the base register so it is written last.
  - For register-to-memory moves, similarly handles pre-inc/dec, pre-modify, non-offsettable indexed forms, update stores, temporary base-register addition, and base-register restoration.
  - Emits one component move per register chunk except when an update load/store already emitted the first component.

- Fusion load support:
  - `fusion_gpr_load_p` validates addis/target registers, addis value, optional zero/sign extension, GPR-load memory shape, and `PLUS`/`LO_SUM` addressing. If addis and target differ, it requires the target not be mentioned in the memory, addis register dead after the peephole, and target not be the stack pointer.
  - `expand_fusion_gpr_load` rebuilds the memory address from `addis_value` and offset, wraps it in `UNSPEC_FUSION_GPR`, emits the target set, and adds an explicit sign extension when a sign-extending load was fused via a zero-extending load.
  - `emit_fusion_addis` chooses literal assembly syntax for `lis`, `addis`, TOC-relative high parts, TOC-relative symbol-plus-offset, and 32-bit ELF constants.
  - `emit_fusion_load` chooses the low-part syntax for integer offsets, TOC-relative offsets, TOC-relative symbol-plus-offset, and 32-bit ELF constants, otherwise raises `fatal_insn`.
  - `emit_fusion_gpr_load` strips `ZERO_EXTEND`, splits the address, chooses `lbz`, `lhz`, `lwz`, or `ld` based on memory mode, emits the addis, emits the D-form load, and returns `""` because it already emitted assembly.

- `rs6000_atomic_assign_expand_fenv`:
  - Without hard float, optionally builds external glibc helper declarations for `__atomic_feholdexcept`, `__atomic_feclearexcept`, and `__atomic_feupdateenv`, then builds calls using an addressable temporary double.
  - With hard float, builds tree expressions that read FPSCR with `mffs`, mask exception/rounding fields through `VIEW_CONVERT_EXPR` to `uint64_type_node`, and restore state with `mtfsf`.
  - Produces three expressions through output pointers: hold, clear, and update.

- Vector conversion emitters:
  - The `float2` helpers use endian-dependent `xxpermdi`, convert two vector halves, and merge even words with `vmrgew`.
  - Signedness selects between signed and unsigned VSX conversion generator functions.

- Name mangling hooks:
  - `rs6000_mangle_function_version_assembler_name` rejects `gnu_inline` function versions, rejects virtual multiversioning, reads the `target` attribute, and appends either `"default"` or a sorted target-attribute string to the assembler name.
  - `rs6000_mangle_decl_assembler_name` first maps complex multiply/divide builtins to IBM or IEEE 128-bit helper names. It then maps long double builtins to `*ieee128` symbols when `long double` is IEEE 128-bit, including special-case names and printf/scanf variants. Finally it appends resolver or version suffixes for function multiversioning.

- Remaining hooks:
  - `rs6000_optab_supported_p` only restricts `rsqrt_optab` to speed optimization plus reciprocal estimate support; all other optabs return true.
  - `rs6000_constant_alignment` raises string constant alignment to at least word alignment under strict alignment or non-size optimization.
  - `rs6000_starting_frame_offset` returns zero for downward-growing frames, otherwise `RS6000_STARTING_FRAME_OFFSET`.
  - `rs6000_predict_doloop_p` predicts failure for non-innermost loops and logs when detailed dumping is active.
  - `rs6000_cannot_substitute_mem_equiv_p` rejects MEM equivalence substitution for `AND` addresses.
  - `rs6000_invalid_conversion` forbids conversions to or from MMA opaque `XOmode` and `OOmode` when the source and destination modes differ.

- Vector constant packing and recognition:
  - `vec_const_128bit_to_bytes` zeros the output info, infers mode for `CONST_INT`, rejects oversized modes, and accepts `CONST_INT`, `CONST_DOUBLE`, `CONST_VECTOR`, and `VEC_DUPLICATE`.
  - Integer and floating scalar constants are splatted to fill 128 bits; vector constants use endian-aware element placement; duplicate constants repeat elements without endian reversal.
  - The function fills byte, half-word, word, and double-word arrays and records whether all lanes at each width are identical.
  - `constant_generates_lxvkq` matches Power10 IEEE 128-bit constants whose low three words are zero and whose first word is one of the LXVKQ encodable bit patterns.
  - `constant_generates_xxspltiw` accepts all-equal word splats that are not better encoded by byte, half-word, or easy small-immediate vector splats.
  - `constant_generates_xxspltidp` accepts repeated 64-bit values representable as valid single-precision immediates, excluding most NaNs and subnormals that the instruction cannot or should not encode.

- `rs6000_opaque_type_invalid_use_p`:
  - Returns false immediately under `TARGET_MMA`.
  - Otherwise checks assignment LHS type, inline asm input/output operand types, and call argument types for `vector_quad_type_node` or `vector_pair_type_node`.
  - Emits a user-facing error mentioning the required `-mmma` option and returns true on first invalid use.

## State and Side Effects

- `prepend_p_to_next_insn` is file-static mutable state connecting final prescan and opcode emission.
- `rs6000_code_end` temporarily mutates global compiler state including `current_function_decl`, `cfun`, section selection, function start/end output state, and instruction-length state.
- Splitters and expanders mutate the RTL instruction stream with `emit_insn`, `emit_move_insn`, and direct `SET` generation.
- Fusion assembly helpers directly write assembly through `output_asm_insn` and can abort compilation with `fatal_insn` for unexpected forms.
- `rs6000_atomic_assign_expand_fenv` lazily initializes GC-tracked static trees `atomic_hold_decl`, `atomic_clear_decl`, and `atomic_update_decl`.
- Name-mangling hooks can emit diagnostics (`error_at`, `sorry`) and allocate/free temporary strings.
- `rs6000_emit_xxspltidp_v2df` can emit an `inform` diagnostic for subnormal input values before emitting the instruction.
- `rs6000_opaque_type_invalid_use_p` emits errors as part of validation, not just boolean status.
- The final `targetm` object initializes the target hook table for the backend; exact hook macro definitions are outside this chunk.

## Dependencies

- GCC RTL and recog infrastructure: `rtx`, `rtx_insn`, `machine_mode`, `PATTERN`, `single_set`, `extract_insn_cached`, `recog_data`, `GET_CODE`, `GET_MODE`, `XEXP`, `XVECEXP`, `XVECLEN`, `XINT`, `SET_DEST`, `SET_SRC`, `REG_P`, `SUBREG_P`, `MEM_P`, `CONST_INT_P`, `CONST_DOUBLE_P`, `SYMBOL_REF_P`, `LABEL_REF_P`, `GEN_INT`, `gen_rtx_*`, `simplify_subreg`, `simplify_gen_subreg`, `gen_highpart`, `gen_lowpart`, `force_reg`, `adjust_address`, and `replace_equiv_address*`.
- RS6000 address and instruction-form helpers from earlier chunks or headers: `address_to_insn_form`, `address_is_prefixed`, `rs6000_offsettable_memref_p`, `adjacent_mem_locations`, `fusion_gpr_addis`, and `fusion_gpr_mem_load`.
- Generated instruction emitters and attributes: `gen_andsi3`, `gen_add3_insn`, `gen_sub3_insn`, `gen_mma_xxmfacc`, `gen_mma_xxmtacc`, `gen_vsx_xxpermdi_*`, `gen_vsx_xvcvdpsp`, `gen_vsx_xvcvsxdsp`, `gen_vsx_xvcvuxdsp`, `gen_vsx_xvcvdpsxws`, `gen_vsx_xvcvdpuxws`, `gen_p8_vmrgew_*`, `gen_xxspltidp_v2df_inst`, `get_attr_indexed`, `get_attr_update`, `get_attr_sign_extend`, `get_attr_maybe_prefixed`, `get_attr_prefixed`, and `get_attr_max_prefixed_insns`.
- Target feature/configuration macros and globals: `TARGET_PREFIXED`, `TARGET_PCREL`, `TARGET_P9_VECTOR`, `TARGET_P8_FUSION_SIGN`, `TARGET_POWERPC64`, `TARGET_64BIT`, `TARGET_32BIT`, `TARGET_VSX`, `TARGET_MMA`, `TARGET_LINK_STACK`, `TARGET_TOC`, `TARGET_MINIMAL_TOC`, `TARGET_SINGLE_PIC_BASE`, `TARGET_UPDATE`, `TARGET_ELF`, `TARGET_XCOFF`, `TARGET_HARD_FLOAT`, `TARGET_FLOAT128_TYPE`, `TARGET_FLOAT128_HW`, `TARGET_IEEEQUAD`, `TARGET_LONG_DOUBLE_128`, `TARGET_POWER10`, `TARGET_IEEE128_CONSTANT`, `TARGET_SPLAT_WORD_CONSTANT`, and `TARGET_SPLAT_FLOAT_CONSTANT`.
- Register and mode predicates/macros: `FP_REGNO_P`, `ALTIVEC_REGNO_P`, `INT_REGNO_P`, `VSX_REGNO_P`, `HARD_REGISTER_NUM_P`, `FLOAT128_2REG_P`, `VECTOR_MODE_P`, `VECTOR_ALIGNMENT_P`, `DECIMAL_FLOAT_MODE_P`, `EASY_VECTOR_15`, `Pmode`, `SImode`, `DImode`, `SFmode`, `DFmode`, `TFmode`, `TCmode`, `KCmode`, `ICmode`, `OOmode`, `XOmode`, `V1TImode`, `V2DFmode`, `V2DImode`, `V4SFmode`, `V4SImode`, and `V16QImode`.
- GCC tree, cgraph, and builtin infrastructure: `tree`, `gimple`, `gassign`, `gasm`, `gcall`, `dyn_cast`, `build_decl`, `build_function_type_list`, `build_call_expr`, `build1`, `build2`, `build4`, `create_tmp_var_raw`, `fold_convert`, `TYPE_MODE`, `TYPE_CANONICAL`, `TYPE_MAIN_VARIANT`, `DECL_*`, `TREE_*`, `cgraph_node`, `rs6000_builtin_decls`, and `BUILT_IN_*`.
- Assembly and section APIs: `FILE`, `fprintf`, `sprintf`, `output_asm_insn`, `ASM_GENERATE_INTERNAL_LABEL`, `ASM_OUTPUT_LABEL`, `ASM_DECLARE_FUNCTION_NAME`, `ASM_WEAKEN_DECL`, `assemble_name`, `switch_to_section`, `targetm.asm_out.*`, `text_section`, `DOUBLE_INT_ASM_OP`, and `asm_out_file`.
- Floating-point representation helpers: `CONST_DOUBLE_REAL_VALUE`, `real_to_target`, `real_from_target`, `exact_real_truncate`, `REAL_VALUE_TO_TARGET_SINGLE`, and `REAL_VALUE_TYPE`.
- Generated GC metadata and target initialization: `GTY(())`, `TARGET_INITIALIZER`, and `gt-rs6000.h`.

## Risks and Edge Cases

- The chunk begins mid-function, so line 26647 can only be interpreted as trailing control flow from the previous chunk.
- `pcrel_opt_valid_mem_p`, `prefixed_load_p`, and `prefixed_store_p` depend on exact agreement between `reg_to_non_prefixed`, address classification, and machine description attributes. Any mismatch can mark an instruction prefixed/non-prefixed incorrectly or enable an invalid PC-relative optimization.
- `is_lfs_stfs_insn` assumes the `PARALLEL` order is `SET` then `CLOBBER`; equivalent RTL with reversed order would be rejected.
- `prefixed_load_p` and `prefixed_store_p` call `extract_insn_cached` and inspect `recog_data`; callers must only pass recognizable insns where operand order follows the load/store convention used here.
- `prefixed_paddi_p` only inspects the second operand of `PLUS` for constants. Canonicalization must ensure constants are there.
- `rs6000_asm_output_opcode` uses one global flag. Multi-line templates rely on it being cleared immediately after the first opcode; missed prescan/opcode pairing could mis-prefix assembly.
- `rs6000_adjust_insn_length` uses a conservative length model. It can overestimate to satisfy prefixed-instruction boundary requirements, but underestimation would be dangerous for branch distances and alignment.
- `rs6000_code_end` performs low-level global state surgery around a synthetic function. Missing state restoration would affect subsequent finalization, but this function attempts to reset `cfun`, `current_function_decl`, and instruction lengths.
- `rs6000_split_logical_di` asserts that constant logical splitting with complements is not requested. Callers must avoid that combination.
- Multi-register move splitting is sensitive to endian order, register overlap, update addressing, base-register aliasing, and MMA accumulator state. Reordering component moves can silently corrupt multi-register values.
- Some `OOmode`/`XOmode` paths build registers with `gen_rtx_REG` instead of subregs because the modes are opaque. This avoids invalid subregs but relies on hard-register numbering matching the opaque-mode layout.
- Fusion helpers use `fatal_insn` for unexpected address forms. The peephole predicate must be kept in sync with the emitters so accepted candidates are always printable.
- `expand_fusion_gpr_load` implements sign-extending fusion by emitting a zero-extending fused load plus explicit sign extension; endian-dependent subregister extraction must match the loaded byte/half/word layout.
- The atomic floating environment tree construction uses bit masks for FPSCR fields. These masks are architecture-specific and hard to validate locally from this chunk alone.
- Name remapping for IEEE 128-bit long double builtins depends on builtin IDs, suffix tests, function argument modes, and libc symbol conventions. Changes in libc naming or builtin signatures can break compatibility.
- `rs6000_mangle_decl_assembler_name` checks `name[len - 1]` after earlier branches; builtin identifiers are expected non-empty.
- `vec_const_128bit_to_bytes` treats scalar `CONST_INT` with unspecified mode as `DImode` and splats it. Callers needing smaller scalar semantics must pass the intended mode.
- `constant_fp_to_128bit_vector` stores `real_to_target` output into `long real_words[]`; correctness assumes GCC's target real encoding contract and word ordering match the endian reversal here.
- `constant_generates_xxspltidp` rejects many NaN/subnormal bit patterns and permits only selected NaN/infinity patterns before SF truncation. This is a semantic selection policy, not merely a bit-pattern test.
- `rs6000_opaque_type_invalid_use_p` checks only currently expected statement forms: assignments, inline asm, and calls. Other future GIMPLE forms carrying opaque MMA types would need additional coverage.

## Unresolved Cross-Chunk References

- The function ending at lines 26647-26656 starts before this chunk; its name, inputs, and full predicate logic are not visible.
- Definitions of `enum non_prefixed_form`, `enum insn_form`, `address_to_insn_form`, and `address_is_prefixed` are outside this chunk and determine much of the prefixed-instruction behavior.
- Machine description patterns and attributes that call `prefixed_load_p`, `prefixed_store_p`, `prefixed_paddi_p`, split logical operations, split multi-register moves, and emit fusion sequences are not visible here.
- Hook macro bindings that connect the static functions in this chunk to `TARGET_*` entries are likely defined earlier in this file or in included target macro headers; this chunk only shows `targetm = TARGET_INITIALIZER`.
- The declaration and intended layout of `vec_const_128bit_type` is outside this range; this chunk infers its fields from writes to `bytes`, `half_words`, `words`, `double_words`, `original_size`, and boolean flags.
- The generated emitters, predicates, and attributes used here come from GCC machine descriptions or generated headers, not from this chunk.
- Feature gating for callers is outside the range. Many helpers assume target options such as Power8 fusion, Power9 vector, Power10, VSX, MMA, PC-relative addressing, hard float, or float128 support have already been validated.
- The generated `gt-rs6000.h` contents are not visible, so GC root coverage for the static `GTY(())` trees is only known by inclusion convention.
