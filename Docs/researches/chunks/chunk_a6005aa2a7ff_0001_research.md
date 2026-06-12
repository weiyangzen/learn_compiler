# Chunk Research: chunk_a6005aa2a7ff_0001

Source path: `sources/gcc/gcc/config/aarch64/aarch64.cc`
Line range: 1-8307

## Scope

This chunk is the opening quarter of GCC's AArch64 backend implementation file. It establishes the include surface, target-global state, tuning and CPU tables, attribute metadata, system-register lookup support, ABI classification helpers, SVE/SME vector-mode utilities, immediate and address expansion helpers, SVE constant expansion, register-save logic for SME mode switches, and the beginning of AAPCS64 function argument layout.

The chunk ends exactly after the opening comments and first branch of `aarch64_function_arg_padding`; the subsequent block-register padding and later call/varargs/prologue/target-hook registration logic is outside this chunk.

## APIs And Data Defined In This Chunk

### Global constants, state, and tables

- Defines `IN_TARGET_CODE`, convenience constants such as `POINTER_BYTES` and `MAX_SET_SIZE`, and fallback target feature macros.
- Defines AArch64 shared-state flags `AARCH64_STATE_SHARED`, `AARCH64_STATE_IN`, and `AARCH64_STATE_OUT` used by `arm::{in,out,inout,preserves}` and `arm::new`.
- Defines `simd_immediate_check` and `simd_immediate_info`, including constructors for scalar FP immediates, integer immediates, SVE `INDEX`-style values, and `PTRUE` patterns.
- Defines `pure_scalable_type_info`, a local helper class that classifies AAPCS64 Pure Scalable Types (PSTs), splits them into vector/predicate register pieces, and constructs `REG`/`PARALLEL` RTX locations for arguments and returns.
- Defines target-global variables:
  - `aarch64_cmodel`
  - `aarch64_tpidr_register`
  - `aarch64_sve_vg`
  - `aarch64_tune`
  - `aarch64_pcrelative_literal_loads`
  - `aarch64_use_frame_pointer`
  - `aarch64_tune_params`
  - `tls_get_addr_libfunc`
- Defines tuning/CPU metadata arrays:
  - `aarch64_fusible_pairs`
  - `aarch64_tuning_flags`
  - `aarch64_tuning_override_functions`
  - `all_architectures`
  - `all_cores`
- Defines `sysreg_t`, `aarch64_sysregs`, and lazy `sysreg_map` lookup infrastructure for system-register validation.
- Defines condition-code string tables:
  - `aarch64_condition_codes`
  - `aarch64_sve_condition_codes`
- Defines vector classification bit flags:
  - `VEC_ADVSIMD`
  - `VEC_SVE_DATA`
  - `VEC_SVE_PRED`
  - `VEC_STRUCT`
  - `VEC_PARTIAL`
  - `VEC_ANY_SVE`
  - `VEC_ANY_DATA`
- Defines `bitmask_imm_mul`, a table used to replicate smaller immediate patterns into 64-bit logical-immediate candidates.

### Attribute handling

This chunk registers and validates GNU and `arm::` attributes:

- GNU attributes include `aarch64_vector_pcs`, `preserve_none`, `indirect_return`, `arm_sve_vector_bits`, Advanced SIMD/SVE type markers, and optional PE/COFF DLL attributes.
- `arm::` attributes include `streaming`, `streaming_compatible`, `locally_streaming`, `new`, `preserves`, `in`, `out`, and `inout`.
- `handle_aarch64_vector_pcs_attribute` rejects applying vector PCS to SVE function types.
- `handle_arm_new` validates `arm::new` on function definitions, checks state strings, rejects creating a new state that the function type shares with callers, and canonicalizes duplicate state-string arguments.
- `handle_arm_shared` validates `arm::{in,out,inout,preserves}` on function types, checks consistency with previous shared-state attributes, and canonicalizes state-string arguments without mutating shared type attributes in place.
- `aarch64_check_state_string`, `aarch64_lookup_shared_state_flags`, `aarch64_fndecl_has_new_state`, and `aarch64_merge_string_arguments` are the main local building blocks.

### System-register lookup

- `aarch64_register_sysreg` inserts a register name and metadata into `sysreg_map`, asserting no duplicate.
- `aarch64_init_sysregs` lazily allocates and populates the hash map from `aarch64_sysregs`.
- `aarch64_lookup_sysreg_map` is the public-safe lookup API and guards against direct use of an uninitialized map.

### ABI and calling convention helpers

Key functions in this chunk include:

- `aarch64_function_abi` and `aarch64_fndecl_abi`, which cache or recover a function declaration's PCS variant.
- `aarch64_simd_abi`, `aarch64_sve_abi`, `aarch64_preserve_none_abi`, and `aarch64_ms_variadic_abi`, which lazily initialize predefined ABI descriptors and hard-register clobber sets.
- `aarch64_fntype_abi`, which selects Windows variadic, vector PCS, preserve-none, SVE PCS, or default ABI based on function type attributes and PST argument/return use.
- PSTATE/SME state helpers:
  - `aarch64_fntype_pstate_sm`
  - `aarch64_fntype_shared_flags`
  - `aarch64_fntype_pstate_za`
  - `aarch64_fntype_isa_mode`
  - `aarch64_fndecl_is_locally_streaming`
  - `aarch64_fndecl_pstate_sm`
  - `aarch64_fndecl_has_state`
  - `aarch64_fndecl_pstate_za`
  - `aarch64_fndecl_isa_mode`
  - `aarch64_cfun_incoming_pstate_sm`
  - `aarch64_cfun_incoming_pstate_za`
  - `aarch64_cfun_shared_flags`
  - `aarch64_cfun_has_new_state`
  - `aarch64_cfun_enables_pstate_sm`
  - `aarch64_cfun_has_state`
  - `aarch64_call_switches_pstate_sm`
- `aarch64_gen_callee_cookie`, `aarch64_insn_callee_abi`, and related cookie decoders encode/decode callee ABI, required ISA mode, and `indirect_return` state in an RTL integer.
- `aarch64_function_ok_for_sibcall` enforces tail-call compatibility across ABI variants, PSTATE.SM requirements, shared ZA/ZT0 state, and BTI `indirect_return` constraints.
- `aarch64_pass_by_reference`, `aarch64_function_value`, `aarch64_return_in_memory`, `aarch64_layout_arg`, `aarch64_function_arg`, `aarch64_init_cumulative_args`, and `aarch64_function_arg_advance` implement major pieces of AAPCS64 argument and return placement.

### Register, DWARF, and target hook helpers

- `aarch64_ira_change_pseudo_allocno_class` avoids choosing `POINTER_AND_FP_REGS` as an allocation class when a concrete `GENERAL_REGS` or `FP_REGS` choice is better.
- `aarch64_debugger_regno`, `aarch64_dwarf_frame_reg_mode`, `aarch64_output_cfi_directive`, and `aarch64_dw_cfi_oprnd1_desc` map hard registers to DWARF and handle AArch64-specific CFI.
- `aarch64_hard_regno_nregs`, `aarch64_hard_regno_mode_ok`, `aarch64_hard_regno_call_part_clobbered`, `aarch64_regmode_natural_size`, `aarch64_hard_regno_caller_save_mode`, and `aarch64_get_reg_raw_mode` define hard-register allocation, save, clobber, and builtin-apply behavior.
- `aarch64_function_value_regno_p`, `aarch64_function_arg_regno_p`, `aarch64_function_arg_boundary`, and the beginning of `aarch64_function_arg_padding` expose call ABI register and stack-layout decisions.

### Vector and SVE/SME helpers

This chunk contains a dense SVE/Advanced SIMD mode utility layer:

- `aarch64_classify_vector_mode` and `aarch64_classify_vector_memory_mode` classify modes as Advanced SIMD, SVE data, SVE predicate, tuple/structure, or partial.
- `aarch64_advsimd_struct_mode_p`, `aarch64_sve_mode_p`, `aarch64_sve_pred_mode`, `aarch64_sve_int_mode`, `aarch64_vectorize_related_mode`, `aarch64_get_mask_mode`, and related helpers map between scalar/vector/predicate modes.
- `aarch64_instruction_selection` rewrites vector boolean equality selects into inequality selects to avoid extra SVE predicate inversion.
- SVE predicate helpers include:
  - `aarch64_ptrue_all`
  - `aarch64_ptrue_reg`
  - `aarch64_pfalse_reg`
  - `aarch64_partial_ptrue_length`
  - `aarch64_svpattern_for_vl`
  - `aarch64_sve_same_pred_for_ptest_p`
  - `aarch64_sve_packed_pred`
  - `aarch64_sve_fp_pred`
  - `aarch64_sve_emit_masked_fp_pred`
  - `aarch64_convert_sve_data_to_pred`
- SVE/SME vector-length immediate helpers include:
  - `aarch64_fold_sve_cnt_pat`
  - `aarch64_sve_cnt_immediate_p`
  - `aarch64_output_sve_cnt_immediate`
  - `aarch64_sve_scalar_inc_dec_immediate_p`
  - `aarch64_output_sve_scalar_inc_dec`
  - `aarch64_sve_rdvl_immediate_p`
  - `aarch64_output_sve_rdvl`
  - `aarch64_sve_addvl_addpl_immediate_p`
  - `aarch64_output_sve_addvl_addpl`
  - `aarch64_sve_vector_inc_dec_immediate_p`
  - `aarch64_output_sve_vector_inc_dec`
  - `aarch64_sme_vq_immediate`
  - `aarch64_rdsvl_immediate_p`
  - `aarch64_output_rdsvl`
  - `aarch64_addsvl_addspl_immediate_p`
  - `aarch64_output_addsvl_addspl`
- `aarch64_sme_mode_switch_regs` records and emits save/restore code around PSTATE.SM changes, grouping saves into GPR, 128-bit memory, SVE predicate memory, and SVE data memory areas.
- `aarch64_guard_switch_pstate_sm` and `aarch64_switch_pstate_sm` emit the control-flow guard and `SMSTART`/`SMSTOP` switch operations.

### Immediate, address, and move expansion

Important emission helpers in this chunk:

- `aarch64_cb_rhs`, `aarch64_gen_compare_reg`, `aarch64_gen_compare_reg_maybe_ze`, `aarch64_gen_compare_split_imm24`, `aarch64_gen_compare_zero_and_branch`, and `aarch64_gen_test_and_branch` build comparisons and conditional branches.
- `aarch64_maxmin_plus_const` recognizes min/max plus constant patterns that can become flag-setting add/sub plus conditional select/inc/invert.
- `aarch64_tls_get_addr`, `tls_symbolic_operand_type`, and `aarch64_load_symref_appropriately` lower symbol references for absolute, GOT, TLS GD, TLS descriptor, TLS IE, TLS LE, and tiny/small model cases.
- `aarch64_emit_move`, `aarch64_split_move`, `aarch64_split_128bit_move`, `aarch64_split_simd_move`, and `aarch64_sve_reinterpret` handle move expansion and splitting.
- Logical and move immediate classifiers include:
  - `aarch64_bitmask_imm`
  - `aarch64_is_mov_xn_imm`
  - `aarch64_move_imm`
  - `aarch64_internal_mov_immediate`
  - `aarch64_mov128_immediate`
  - `aarch64_uimm12_shift`
  - `aarch64_movk_shift`
  - `aarch64_and_bitmask_imm`
- `aarch64_add_offset`, `aarch64_split_add_offset`, `aarch64_add_sp`, and `aarch64_sub_sp` lower constant and polynomial stack/address offsets, including SVE `ADDVL`/`ADDPL`, `CNT*`, and SME vector-length-relative forms.
- `aarch64_expand_mov_immediate` is a central constant/symbol move expander. It routes symbolic constants through `aarch64_classify_symbol`, handles polynomial VL offsets, falls back through constant pools, lowers SVE predicate/data constants, and otherwise emits scalar immediate sequences.
- `aarch64_stack_protect_canary_mem` builds stack protector guard memory references for global and system-register-based guard modes.
- `aarch64_emit_sve_pred_move`, `aarch64_expand_sve_mem_move`, `aarch64_maybe_expand_sve_subreg_move`, and `aarch64_split_sve_subreg_move` handle SVE move semantics, with special big-endian subreg reversal handling.
- `aarch64_expand_sve_dupq`, `aarch64_expand_sve_ld1rq`, `aarch64_expand_sve_const_vector`, and `aarch64_expand_sve_const_pred` are the main SVE constant expansion routines.

## Control Flow

### Startup-style initialization

Most tables are static and macro-generated from `.def` and tuning header files. System-register lookup is lazy: `aarch64_lookup_sysreg_map` initializes `sysreg_map` on first use, then returns metadata pointers for later validation paths.

ABI descriptors are also lazy. Functions such as `aarch64_sve_abi` and `aarch64_simd_abi` check `initialized_p`, derive clobber sets from `default_function_abi`, clear ABI-preserved registers, then cache the descriptor in the global `function_abis` table.

### Attribute control flow

Attribute handlers validate syntax and semantic consistency immediately. `arm::new` is declaration-only and checks against the function type's shared-state attributes. Shared-state attributes are type attributes and therefore avoid in-place mutation of previously shared type nodes. Both paths feed through `aarch64_merge_string_arguments`, which sorts `STRING_CST` values, removes duplicates, and either updates an old attribute list or returns a canonicalized new list.

### PST classification flow

`pure_scalable_type_info::analyze` rejects erroneous and zero-sized types, recognizes built-in SVE types via `aarch64_sve::builtin_type_p`, then recursively analyzes arrays and records. Arrays multiply element pieces when the count is known and small enough. Records scan fields, skip zero-sized fields, accumulate byte offsets, and return `DOESNT_MATTER` when the type is too large for register-vs-memory decisions to matter. `add_piece` opportunistically merges consecutive homogeneous pieces into tuple modes.

Argument and return paths rely on this PST result:

- `IS_PST` uses vector/predicate register counts.
- `DOESNT_MATTER` delegates to normal memory-passing rules and asserts that memory passing is indeed required.
- `NO_ABI_IDENTITY` and `ISNT_PST` fall back to normal scalar/aggregate/HFA/HVA rules.

### Argument and return control flow

`aarch64_layout_arg` is the key per-argument state machine:

1. It is idempotent per argument via `pcum->aapcs_arg_processed`.
2. Windows Arm64 variadic calls are routed to `aarch64_ms_variadic_abi_layout_arg`, using only core registers and stack layout.
3. PST arguments use SVE vector and predicate register cursors (`aapcs_nvrn`, `aapcs_nprn`) and may emit hard errors for invalid unprototyped SVE calls.
4. Non-PST full SVE modes are treated as ABI-equivalent integer modes when appropriate.
5. HFA/HVA candidates allocate FP/SIMD registers first.
6. Remaining register arguments allocate core registers, including preserve-none register numbering and even-register alignment for 16-byte-aligned two-word values.
7. Arguments that do not fit are placed on the stack, with ABI-change warnings for historical GCC 9, GCC 13.1, and GCC 14.1 alignment behavior.

`aarch64_function_arg_advance` commits the next-register and stack-word counters after `aarch64_layout_arg` has calculated them. If the call requires a PSTATE.SM switch, it records FP/predicate argument registers that need preservation.

`aarch64_function_value` mirrors this logic for return values, using PST register mapping, HFA/HVA returns in V registers, small integer-like aggregates in R registers, and special SVE partial-vector treatment.

### Immediate and symbol expansion flow

`aarch64_expand_mov_immediate` is a layered dispatcher:

- Symbolic and polynomial constants are stripped into base plus offset.
- Nonconstant VL offsets require SVE; simple CNT/RDVL forms can be emitted directly.
- Other symbolic constants are classified by `aarch64_classify_symbol`; some are forced to memory, some are loaded with GOT/TLS forms, and some use absolute/tiny relocation patterns.
- SVE predicate constants are normalized to `VNx16BImode` when possible and expanded through PTRUE/WHILE/EOR/TRN/data-compare strategies.
- SVE data constants try LD1RQ, Advanced SIMD duplication, scalar broadcast, INDEX, select, per-pattern expansion, or memory.
- Scalar integer constants fall through to `aarch64_internal_mov_immediate`, which searches for one- to four-instruction MOV/MOVK/logical/add/xor sequences.

### SME mode-switch save/restore flow

`aarch64_sme_mode_switch_regs` accumulates registers that must survive `SMSTART SM` or `SMSTOP SM`, classifies each save location, and emits prologue/epilogue in inverse order. It uses GPR moves for small FP values, pre/post-indexed paired memory operations for 128-bit values where possible, and dynamically sized SVE stack areas for predicate and data registers. Stack allocation is local to the mode switch rather than preallocated in the frame.

## State And Invariants

- `sysreg_map` must only be accessed through `aarch64_lookup_sysreg_map`; direct access risks null dereference.
- `pure_scalable_type_info` instances are single-use for `analyze`, enforced by `pieces.is_empty`.
- PST piece counts are capped by `MAX_PIECES`, tied to `NUM_FP_ARG_REGS + NUM_PR_ARG_REGS`.
- ABI descriptor initialization is memoized in `function_abis`; clobber sets must match PCS preservation promises.
- `CUMULATIVE_ARGS` tracks separate cursors for core, SIMD/FP, predicate, stack size, shared ZA/ZT0 flags, and pending SME mode-switch argument saves.
- `aarch64_layout_arg` uses `aapcs_arg_processed` to avoid recomputing or double-advancing a single argument.
- Polynomial offsets encode SVE/SME vector-length dependence through `poly_int64` coefficients; code must distinguish current VL from SME streaming VL via `force_isa_mode`.
- Big-endian SVE move helpers preserve the distinction between memory lane order and architectural lane order.
- Several routines rely on `gcc_assert` or `gcc_unreachable` rather than recoverable diagnostics because they are called after generic GCC validation should have constrained inputs.

## Dependencies

This chunk depends heavily on GCC core infrastructure:

- RTL: `rtx`, `rtx_insn`, `gen_rtx_*`, `emit_insn`, `emit_move_insn`, `force_reg`, `force_const_mem`, `REG_P`, `MEM_P`, `CONST_VECTOR_P`, `UNSPEC`, `PARALLEL`.
- Tree/GIMPLE: `tree`, `TYPE_*`, `DECL_*`, `TREE_CODE`, `lookup_attribute`, `gimple_build_assign`, `gsi_replace`, vector boolean type predicates.
- Target and ABI framework: `targetm`, `predefined_function_abi`, `function_abis`, `default_function_abi`, `CUMULATIVE_ARGS`, `function_arg_info`.
- AArch64-specific generated interfaces: `gen_*` instruction constructors, register number macros, mode macros, `aarch64-sys-regs.def`, `aarch64-arches.def`, `aarch64-cores.def`, `aarch64-fusion-pairs.def`, `aarch64-tuning-flags.def`, tuning model headers, SVE/SME unspec codes, and feature flags.
- Vector/mode helpers: `GET_MODE_*`, `FOR_EACH_MODE_IN_CLASS`, `opt_machine_mode`, `poly_int64`, `poly_uint64`, `rtx_vector_builder`, `aarch64_sve::builtin_type_p`, `aarch64_full_sve_mode`, `aarch64_v128_mode`.
- Diagnostics and options: `error`, `error_at`, `inform`, `fatal_error`, `warn_psabi`, `TARGET_SVE`, `TARGET_FLOAT`, `TARGET_SIMD`, `TARGET_GENERAL_REGS_ONLY`, `TARGET_AARCH64_MS_ABI`.

## Risks And Fragile Areas

- ABI compatibility is highly sensitive in `aarch64_layout_arg`, `aarch64_function_arg_alignment`, and related warning code. Small changes can silently alter parameter passing for C/C++ aggregates, bit-fields, `_BitInt`, or enum variants.
- PST analysis has subtle "does not matter" cases that are valid only because both PST and non-PST paths pass/return in memory. Reusing `DOESNT_MATTER` in a register-placement context would be wrong.
- SVE/SME mode sizes are polynomial. Any accidental conversion to constant size can break scalable-vector correctness or reject valid code.
- `aarch64_add_offset` must avoid transient stack deallocation when adjusting SP; instruction ordering is a correctness property, not only an optimization.
- Big-endian SVE subreg moves and constants are fragile because RTL subregs, register lane order, and memory lane order differ.
- `aarch64_expand_mov_immediate` centralizes many unrelated constant forms. Changes there can affect symbol relocation validity, TLS models, constant-pool use, SVE availability diagnostics, and scalar immediate costs.
- The system-register map stores raw names from static tables using `nofree_string_hash`; duplicate names assert in checking builds.
- Several output helpers return pointers to static buffers. They are suitable for GCC asm output patterns but should not be assumed reentrant or persistent across subsequent calls.
- Attribute handlers mutate or rebuild tree argument lists. Mutating type attributes in place is intentionally avoided because types are shared; doing so elsewhere could corrupt unrelated declarations.
- SME mode-switch save code uses on-demand stack allocation around switch instructions. It must remain consistent with stack alignment, live register analysis, and caller/callee ABI preservation.

## Unresolved Cross-Chunk References

- `aarch64_function_arg_padding` continues beyond line 8307 into block-register padding logic; this chunk only includes its beginning.
- Definitions or target-hook registrations for several forward declarations are outside this chunk, including `aarch64_composite_type_p`, `aarch64_vfp_is_call_or_return_candidate`, `aarch64_vector_mode_supported_p`, `aarch64_address_cost`, `aarch64_builtin_support_vector_misalignment`, `aarch64_simd_container_mode`, and `aarch64_print_address_internal`.
- The target hook macro table that binds many static functions in this chunk to GCC hooks appears later in the file.
- `aarch64_classify_symbol`, `aarch64_load_tp`, `aarch64_simd_valid_mov_imm`, `aarch64_full_sve_mode`, `aarch64_v128_mode`, `aarch64_sve_index_immediate_p`, `aarch64_pad_reg_upward`, and many generated `gen_*` routines are referenced but not defined in this line range.
- The prologue/epilogue frame layout that consumes `aarch64_add_sp`, `aarch64_sub_sp`, register save modes, and SME mode-switch helpers is later in the file.
- Varargs handling beyond the Windows variadic layout helper, including `aarch64_gimplify_va_arg_expr` mentioned in comments, is outside this chunk.
- Final interactions between `CUMULATIVE_ARGS` state, call expansion, sibling-call emission, and final ABI cookies require later chunks for complete control-flow tracing.
