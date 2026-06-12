# Research: sources/gcc/gcc/config/aarch64/aarch64.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a6005aa2a7ff_0001: lines 1-8307
- chunk_dbaf7408da41_0002: lines 8308-16847
- chunk_aa8ddf51ebe6_0003: lines 16848-24939
- chunk_5ad6f29bec1d_0004: lines 24940-33421
- chunk_b0382a23691a_0005: lines 33422-34299

## Synthesized Findings

### chunk_a6005aa2a7ff_0001 lines 1-8307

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


### chunk_dbaf7408da41_0002 lines 8308-16847

# Chunk Research: chunk_dbaf7408da41_0002

Source: `sources/gcc/gcc/config/aarch64/aarch64.cc`
Line range: 8308-16847

## Scope

This chunk covers a large middle section of the AArch64 GCC backend. It starts inside ABI stack/register padding logic and then defines major target hooks and helpers for stack probing, frame layout, prologue/epilogue emission, shrink wrapping, address legitimacy, calls, SME/SVE state handling, condition-code selection, operand/address printing, reload support, trampolines, section selection, RTL costs, move costs, callee-save costs, and builtin initialization/folding.

## APIs and Hooks

- `aarch64_pad_reg_upward` chooses register padding direction for block moves and aggregate/complex values, with special handling for big-endian small composites and pure scalable types.
- `aarch64_libgcc_cmp_return_mode` returns `SImode` for libgcc comparison results.
- Stack probing interfaces include `aarch64_emit_probe_stack_range`, `aarch64_output_probe_stack_range`, `aarch64_output_probe_sve_stack_clash`, `aarch64_stack_clash_protection_alloca_probe_range`, `aarch64_emit_stack_tie`, and `aarch64_allocate_and_probe_stack_space`.
- Frame-layout and prologue/epilogue APIs include `aarch64_layout_frame`, `aarch64_expand_prologue`, `aarch64_expand_epilogue`, `aarch64_use_return_insn_p`, `aarch64_use_simple_return_insn_p`, `aarch64_use_late_prologue_epilogue`, `aarch64_frame_pointer_required`, `aarch64_can_eliminate`, and `aarch64_initial_elimination_offset`.
- Callee-save helpers include writeback single/pair push/pop generation, generic pair load/store generation, SVE big-endian save-base adjustment, CFA expression notes, save/restore loops, and shrink-wrap hooks: `aarch64_get_separate_components`, `aarch64_components_for_bb`, `aarch64_disqualify_components`, `aarch64_emit_prologue_components`, `aarch64_emit_epilogue_components`, and `aarch64_set_handled_components`.
- Security/control-flow helpers include return-address signing checks, BTI/PAC/GCS checks and instruction helpers, shadow call stack integration, PAC authentication in epilogues, and MI thunk BTI emission.
- SME/SVE state APIs include extra-live and epilogue-use hooks for ZA/ZT0/lowering state, SVCR save-slot access, TPIDR2 block setup, ZA restoration, ZT0 save/restore, call-argument start/end hooks, and PSTATE.SM transition modeling in call expansion.
- Addressing APIs include register validity checks, `aarch64_classify_index`, `aarch64_classify_address`, prefetch address validation, symbolic address classification, legitimate-address hooks, displacement splitting, address legitimation, anchor offset selection, and label-reference scanning.
- Constant and move predicates include float-as-int reinterpretation, floating zero/constant checks, MOVI suitability, valid FP moves, SIMD/vector constant predicates, rounding-constant predicates, and special SIMD constant generation.
- Call and condition-code APIs include `aarch64_expand_call`, `aarch64_emit_call_insn`, `aarch64_select_cc_mode`, `aarch64_get_condition_code`, and `aarch64_get_condition_code_1`.
- Asm-output APIs include target operand printing, address printing, extra address-constant output, label references, constructor/destructor sections, `casesi` jump-table output, SME `zero` mask formatting, constant-pool section selection, and pool epilogue alignment.
- Reload/register-class APIs include `aarch64_regno_regclass`, `aarch64_secondary_reload`, `aarch64_secondary_memory_needed`, `aarch64_class_max_nregs`, and `aarch64_preferred_reload_class`.
- Cost hooks include `aarch64_address_cost`, `aarch64_branch_cost`, `aarch64_rtx_costs_wrapper`/`aarch64_rtx_costs`, `aarch64_register_move_cost`, `aarch64_memory_move_cost`, `aarch64_callee_save_cost`, `aarch64_frame_allocation_cost`, and `aarch64_insn_cost`.
- Builtin hooks at the end initialize general, SVE, MS-ABI variadic, and subtarget builtins, then dispatch fold requests to the general builtin folder while leaving SVE target folding as `NULL_TREE` in this chunk.

## Control Flow

- Frame layout is the central producer for later prologue/epilogue state. It clears saved-register vectors, marks required GPR/FPR/predicate/SVCR/VG slots, assigns offsets around locals and the hard frame pointer, chooses writeback push/pop candidates, computes `initial_adjust`, `callee_adjust`, `sve_callee_adjust`, and `final_adjust`, and records stack-clash probe candidates.
- Prologue generation consumes the frame object in order: optional PAC signing, shadow-call-stack push, static stack-check probes, initial stack allocation/probing, optional writeback push, frame-chain setup, callee-save stores, VG save, SVE allocation/probing, predicate/vector saves, final allocation/probing, old SVCR save, and local streaming-mode entry.
- Epilogue generation reverses the prologue while handling PSTATE.SM exit before stack restore, stack ties before reading from deallocated areas, frame-pointer based SP restoration for alloca/final adjustments, vector-before-predicate restores, optional writeback pop, delayed CFA restore notes, SCS pop, EH return dispatch, explicit PAC authentication for sibcalls or no `RETAA`, and final return emission.
- Stack probing has separate paths for fixed-size small ranges, fixed-size unrolled ranges, fixed-size loops, and variable SVE-sized allocations. Stack-clash probing tracks the caller guard, guard size, residual probing threshold, and emits blockages/ties to preserve probe ordering.
- Shrink wrapping first identifies separately saveable callee-saved components, excludes unsuitable registers/conditions, augments odd GPR/FPR candidates to improve pair save/restore opportunities, and emits per-component stores/loads with CFI notes.
- Address classification dispatches by RTL code: bare registers, register plus immediate/poly offset, register plus scaled/extended index, pre/post writeback forms, symbolic/literal-pool references, and `LO_SUM` small absolute addresses. It applies mode-specific ranges for SVE data/predicates, AdvSIMD structs, load/store pairs, `TI`/`TF`/`TD`, and literal loads.
- Call expansion normalizes direct vs indirect callees, builds call RTL with ABI cookies, augments return values for shared ZA/ZT0 or private-ZA lazy-save state, emits the call, records PSTATE.SM switch clobbers and VG use when needed, and adds ZA/SME state uses to `CALL_INSN_FUNCTION_USAGE`.
- Operand and address printing map target-specific `%` codes and address forms to final assembly syntax. The code validates operands and emits `output_operand_lossage` when a machine-description pattern supplies an incompatible operand.
- Costing is a large switch over RTL forms. It handles SET, constants, arithmetic/logical operations, shifts, extends, multiply/FMA patterns, comparisons, conditional selects/branches, vector operations, conversions, bitfield forms, ABS/min/max, FRINT unspecs, highpart multiply decompositions, and fallback verbose-cost dumps.

## State and Data

- Persistent per-function state is mostly under `cfun->machine`, especially `cfun->machine->frame`, `reg_is_wrapped_separately`, `call_switches_pstate_sm`, TPIDR2/ZA/ZT0 save buffers, and SME/SVE-related flags.
- `aarch64_frame` fields used in this chunk include saved-register vectors, `reg_offset`, `old_svcr_offset`, `bytes_below_saved_regs`, `bytes_below_hard_fp`, `bytes_above_hard_fp`, `bytes_above_locals`, `frame_size`, adjustment pieces, writeback push/pop candidates, probe registers, `spare_pred_reg`, `emit_frame_chain`, `is_scs_enabled`, and `laid_out`.
- Global target flags and params drive behavior: `flag_stack_clash_protection`, `flag_stack_check`, `param_stack_clash_protection_guard_size`, `aarch64_ra_sign_scope`, `aarch64_ra_sign_key`, `aarch_enable_bti`, `aarch64_enable_gcs`, `aarch64_use_frame_pointer`, `TARGET_SME`, `TARGET_ZA`, `TARGET_SIMD`, `TARGET_SVE`, `TARGET_PAUTH`, `TARGET_FLOAT`, `TARGET_PECOFF`, and tuning tables in `aarch64_tune_params`.
- Register conventions are explicit: `EP0_REGNUM`/`EP1_REGNUM` for stack adjustment temporaries, `STACK_CLASH_SVE_CFA_REGNUM` as SVE/probing anchor, `PROBE_STACK_FIRST_REGNUM`/`SECOND`, `R29`/`R30` for frame chain/LR, predicate registers for SVE saves, and artificial SME state registers such as `LOWERING_REGNUM`, `SME_STATE_REGNUM`, `ZA_REGNUM`, `ZA_SAVED_REGNUM`, `ZT0_REGNUM`, and `TPIDR2_SETUP_REGNUM`.
- The code relies heavily on GCC RTL objects (`rtx`, `rtx_insn`, `rtx_call_insn`), GCC poly-int arithmetic (`poly_int64`, `known_*`, `maybe_*`, `multiple_p`), dataflow liveness (`df_regs_ever_live_p`, entry/exit live bitmaps), CFI notes (`REG_CFA_*`), and machine modes.

## Dependencies

- Earlier chunks define many predicates, constants, structures, MD-generated functions, and helpers used here, including `aarch64_composite_type_p`, `pure_scalable_type_info`, `aarch64_reg_save_mode`, `aarch64_emit_cfi_for_reg_p`, `aarch64_sub_sp`, `aarch64_add_sp`, `aarch64_add_offset`, `aarch64_internal_mov_immediate`, `aarch64_classify_vector_memory_mode`, `aarch64_classify_vector_mode`, symbol classification, ABI/callee-cookie helpers, SME mode-switch helpers, and many `gen_*` RTL patterns.
- GCC middle-end and backend infrastructure dependencies include RTL constructors, emit/final APIs, reload data (`reg_renumber`, `reload_completed`), frame and stack APIs, constant pools/sections, constructor/destructor emission, jump table handling, target hooks, dataflow, EH/nonlocal-goto state, sanitizer flags, and cost infrastructure.
- Machine-description dependencies are especially visible around generated patterns such as probe loops, PAC/BTI/SCS, SVE/SME state operations, pair loads/stores, predicate moves, calls/sibcalls, trampolines, stack ties, and `casesi`.
- Later chunks likely contain the rest of `aarch64_gimple_fold_builtin` and target hook table wiring that installs these functions into GCC’s target interface.

## Risks and Edge Cases

- Stack clash correctness is subtle: the code depends on exact guard-size assumptions, residual thresholds, implicit probes from callee-save stores, blockage/tie scheduling barriers, and no unprobed drop larger than a guard page. Variable SVE-sized frames have a separate dynamic path and explicit CFA handling.
- Big-endian SVE saves need a spare predicate register and adjusted bases for `ST1D`/`LD1D`; incorrect liveness or offset assumptions could corrupt predicate/vector state or produce invalid addresses.
- `poly_int64` frame sizes and offsets are common. Any caller that assumes constant frame size, offset, or mode size must guard with `is_constant`, `known_*`, or `maybe_*`; this chunk has several asserts and fallback paths for scalable SVE/SME cases.
- Prologue/epilogue CFI is highly coupled to frame layout and stack adjustment ordering. Delayed CFI restore notes, `REG_CFA_EXPRESSION`, frame-pointer redefinition, PAC RA-state notes, and SCS notes must remain consistent with emitted instructions.
- PSTATE.SM transitions change interpretation of vector-length-dependent values and are unsafe for normal shrink wrapping. The chunk explicitly disables simple return shrink wrapping for locally streaming functions and uses late prologue/epilogue when PSTATE.SM is enabled.
- Call expansion uses artificial state registers to model SME/ZA/ZT0 side effects. Missing `use_reg`/`clobber_reg` entries would make optimization passes mis-handle state across calls.
- Address classification must match both instruction constraints and final printing. Divergence between `aarch64_classify_address`, `aarch64_print_address_internal`, and MD constraints could produce reload failures or invalid assembly.
- Cost models are approximations. They depend on tuning tables and contain comments noting optimistic or incomplete modeling for by-element vector multiply, min/max FP cost, and instruction-attribute costing.
- Static buffers used for generated asm strings and monotonically increasing local labels are target-output state; they are safe in the normal single-threaded compiler output path but are not reentrant abstractions.
- Several paths use `gcc_assert`, `gcc_unreachable`, or `sorry`, so unusual feature combinations, unhandled scalable stack probes, or invalid machine-description operands can become hard compiler errors.

## Unresolved Cross-Chunk References

- The beginning of this chunk continues from prior ABI padding logic before line 8308; the full `BLOCK_REG_PADDING` behavior needs the previous chunk.
- The definitions of `aarch64_frame`, SME/SVE state helpers, ABI classification, symbol classification, vector-mode classification, and many target flags are outside this chunk.
- MD pattern definitions for all `gen_*` calls are outside this source slice, so the exact RTL patterns and final assembly templates must be checked in `.md` files.
- The target hook registration that connects most static functions to GCC is outside this range.
- `aarch64_gimple_fold_builtin` is cut off at line 16847, so its full dispatch behavior continues in the next chunk.


### chunk_aa8ddf51ebe6_0003 lines 16848-24939

# Chunk Research: chunk_aa8ddf51ebe6_0003

Source path: `sources/gcc/gcc/config/aarch64/aarch64.cc`
Line range: 16848-24939

## Scope

This chunk starts at the end of AArch64 builtin gimple folding and continues through builtin expansion, approximate floating-point expansion helpers, scheduler hooks, the AArch64 vectorizer cost model, target option override and per-function target attribute handling, function multiversioning support, inlining compatibility checks, TLS/symbol classification, varargs ABI support, AAPCS64 HFA/HVA classification, vector-mode selection, type mangling/conversion hooks, Cortex-A53 erratum prescan logic, and SIMD/SVE immediate predicates. The chunk ends inside `aarch64_mask_from_zextract_ops`; that function continues outside the requested range.

## APIs and Entry Points

- Builtin hooks and helpers:
  - tail of builtin gimple folding, lines 16848-16860.
  - `aarch64_expand_builtin`, lines 16864-16879, implements `TARGET_EXPAND_BUILTIN`.
  - `aarch64_builtin_decl`, lines 16882-16895, implements `TARGET_BUILTIN_DECL`.
  - `use_rsqrt_p`, lines 16900-16908, gates approximate reciprocal square-root use.
  - `aarch64_builtin_reciprocal`, lines 16913-16931, returns replacement rsqrt builtins for eligible general builtins.
  - `aarch64_emit_mult`, `aarch64_emit_approx_sqrt`, `aarch64_emit_approx_div`, and `aarch64_emit_opt_vec_rotate`, lines 16941-17172.
- Scheduler hooks:
  - `aarch64_sched_issue_rate`, lines 17175-17179.
  - `aarch64_sched_variable_issue`, lines 17182-17196.
  - `aarch64_sched_first_cycle_multipass_dfa_lookahead`, lines 17198-17204.
  - `aarch64_first_cycle_multipass_dfa_lookahead_guard`, lines 17211-17216.
- Vectorizer cost model:
  - `aarch64_vector_load_decl` and `aarch64_accesses_vector_load_decl_p`, lines 17223-17246.
  - `aarch64_vec_op_count`, lines 17251-17442, records issue-resource counts and cycle estimates.
  - `aarch64_vector_costs`, lines 17445-17579, extends `vector_costs`.
  - `aarch64_vectorize_create_costs`, lines 17600-17604.
  - cost helpers from `aarch64_builtin_vectorization_cost` through `aarch64_external_adjust_stmt_cost`, lines 17712-18748.
  - `aarch64_vector_costs::add_stmt_cost`, lines 18750-18945.
  - loop-cost adjustment, unroll-factor, finish, and loop comparison methods, lines 18950-19415.
- Tuning and target option handling:
  - `aarch64_parse_one_option_token`, `aarch64_parse_boolean_options`, `aarch64_parse_fuse_string`, `aarch64_parse_tune_string`, `aarch64_parse_sve_width_string`, and `aarch64_parse_one_override_token`, lines 19423-19588.
  - `initialize_aarch64_tls_size`, lines 19592-19622.
  - CPU/arch lookup and override parsing helpers, lines 19626-19691.
  - `aarch64_override_options_after_change_1`, lines 19693-19739.
  - `aarch64_override_options_internal`, lines 19748-20004.
  - SLS mitigation and branch-protection helpers, lines 20006-20170.
  - `aarch64_override_options`, lines 20180-20319.
  - `aarch64_override_options_after_change`, `aarch64_offload_options`, `aarch64_init_machine_status`, `aarch64_init_expanders`, `initialize_aarch64_code_model`, `aarch64_option_restore`, and `aarch64_option_print`, lines 20323-20393.
- Per-function target options and attributes:
  - `aarch64_reset_previous_fndecl`, `aarch64_save_restore_target_globals`, `aarch64_fndecl_options`, and `aarch64_set_current_function`, lines 20397-20509.
  - target attribute descriptors and handlers, lines 20514-20741.
  - `aarch64_process_one_target_attr`, `num_occurences_in_str`, and `aarch64_process_target_attr`, lines 20746-20975.
  - `aarch64_option_valid_attribute_p`, lines 20982-21075.
- Function multiversioning:
  - FMV feature data setup and `aarch64_parse_fmv_features`, lines 21077-21229.
  - `aarch64_process_target_version_attr` and `aarch64_option_valid_version_attribute_p`, lines 21234-21341.
  - priority/mask helpers, lines 21347-21429.
  - IFUNC argument type, name mangling, resolver construction, conditional dispatch blocks, dispatcher generation, dispatcher lookup, and version equivalence, lines 21444-21967.
- Inlining and IPA target information:
  - `aarch64_function_attribute_inlinable_p`, lines 21972-21979.
  - `aarch64_tribools_ok_for_inlining_p`, lines 21985-22000.
  - `aarch64_need_ipa_fn_target_info`, `aarch64_update_ipa_fn_target_info`, and `aarch64_can_inline_p`, lines 22016-22198.
- Addressing, TLS, constants, and varargs:
  - `aarch64_tlsdesc_abi_id`, lines 22203-22218.
  - symbol/TLS/address classification helpers, lines 22222-22454.
  - `aarch64_load_tp`, lines 22456-22467.
  - builtin `va_list` construction and `va_start` expansion, lines 22469-22677.
  - `aarch64_gimplify_va_arg_expr`, lines 22681-22974, under `#if TARGET_AARCH64_MS_ABI == 0`.
  - `aarch64_setup_incoming_varargs`, lines 22978-23076.
  - `aarch64_conditional_register_usage`, lines 23078-23125.
- ABI classification and vector modes:
  - `aarch64_member_type_forces_blk`, lines 23129-23149.
  - PSABI warning flags and `aapcs_vfp_sub_candidate`, lines 23164-23401.
  - `aarch64_short_vector_p`, `aarch64_composite_type_p`, and `aarch64_vfp_is_call_or_return_candidate`, lines 23408-23590.
  - `aarch64_struct_value_rtx`, vector-mode support hooks, SVE/Advanced SIMD mode helpers, preferred/autovec mode selection, lines 23594-23858.
- Type and final instruction hooks:
  - `aarch64_convert_to_type`, `aarch64_mangle_type`, `aarch64_invalid_conversion`, and `aarch64_verify_type_context`, lines 23862-23950.
  - `aarch64_prev_real_insn`, `is_madd_op`, `dep_between_memop_and_curr`, `aarch64_madd_needs_nop`, and `aarch64_final_prescan_insn`, lines 23955-24069.
- SIMD/SVE immediate and output helpers:
  - SVE index, arithmetic, saturating arithmetic, bitmask, dup, compare, and float-immediate predicates, lines 24075-24253.
  - Advanced SIMD and SVE move-immediate encoders, lines 24258-24425 and 24553-24720.
  - SVE predicate immediate helpers and FP constant representability, lines 24406-24551.
  - `aarch64_expand_maskloadstore`, `aarch64_simd_valid_mov_imm`, `aarch64_const_vec_fmov_p`, `aarch64_output_simd_mov_imm_low`, ORR/AND/XOR predicates, shift predicates, and SVE predicate validity, lines 24727-24930.
  - start of `aarch64_mask_from_zextract_ops`, lines 24936-24939.

## Control Flow

Builtin dispatch is class-based. Both expansion and declaration lookup extract `DECL_MD_FUNCTION_CODE`, split the high subcode from the low builtin class, then route general builtins to `aarch64_general_*` helpers and SVE builtins to `aarch64_sve::*`. Unsupported classes are treated as unreachable.

Approximate FP expansion is flag and mode gated. `use_rsqrt_p` requires unsafe math and no trapping math, plus either tuning support or low-precision reciprocal-sqrt flags. `aarch64_emit_approx_sqrt` rejects half precision, non-finite/trapping/size-optimized cases for sqrt, builds an all-true predicate for SVE modes, emits `rsqrte`, iterates Newton refinement with `rsqrts`, and handles zero inputs specially for non-reciprocal sqrt to avoid `Inf * 0 -> NaN`. `aarch64_emit_approx_div` follows the same pattern with `frecpe`/`frecps`, optional precision reduction, and a final multiply by the numerator when the numerator is not `1.0`.

Vector rotate expansion first prefers half-element rotates as vector permutes, then uses `XAR` when SHA3/SVE2 support and mode size allow it, then falls back to byte-amount vector permutes. The function asserts it runs before reload because it creates pseudos.

The vectorizer cost model is built around two layers. `aarch64_vec_op_count` stores abstract issue counts, then derives minimum cycles from load/store throughput, general op throughput, predicate throughput, reduction latency, and special rename pressure for selected Neoverse SVE issue models. `aarch64_vector_costs` records per-statement costs, adjusts them based on statement semantics, accumulates issue counts for loop bodies, and makes final adjustments once scalar and vector costs are both known.

`add_stmt_cost` is the main cost-model control point. It lazily analyzes loop info, detects inner-loop scalar duplication, updates the STP-sequence heuristic, refines the target-independent cost kind using scalar/vector subtype checks, adds SVE gather/scatter initialization cost, performs SVE-specific load/store and conversion adjustments, special-cases promote/demote sequences, accounts for embedded comparisons and multiply-add/boolean fusions, counts issue operations, zero-costs stores that feed same-function `vld1` loads, applies external-def vector-construction transfer costs, and records the final ceiling cost.

Loop finish/comparison logic is multi-stage. `finish_cost` adds SVE WHILE predicate costs for fully masked loops, calls `adjust_body_cost`, computes a suggested unroll factor, adds gather/scatter prologue costs, and applies SLP STP-sequence and `vld1` initialization heuristics. `adjust_body_cost` compares scalar and vector issue estimates, caps VF for known short loops, penalizes predicate-limited or duplicate-lane SVE cases, uses pure latency for very low trip counts, scales costs when scalar issue looks faster, and can reduce reduction-heavy vector costs when vector reduction latency is clearly lower. `better_main_loop_than_p` can prefer an unrollable Advanced SIMD loop over SVE and otherwise compares weighted cycle estimates across any subtuning entries.

Target option override first selects CPU, arch, tune, and feature flags, then normalizes global tuning state. `aarch64_override_options` parses `-mcpu`, `-march`, `-mtune`, SLS, and branch-protection strings, resolves defaults and conflicts, computes `selected_arch`/`selected_tune`, sets assembler ISA flags, validates ABI/toolchain combinations, computes `aarch64_sve_vg`, disables shrink wrapping for speculation tracking, then delegates to `aarch64_override_options_internal`. The internal override copies tune parameters, applies generic tuning adjustments, parses `-moverride`, optionally loads user JSON tuning once, validates stack protector and sanitizer combinations, enforces SME state dependencies, initializes code/TLS models, applies prefetch/cache/scheduler/vectorization parameters via `SET_OPTION_IF_UNSET`, and finishes with repeatable post-change alignment/frame-pointer updates.

Target attributes mutate the same global option space temporarily. Attribute validation saves current target options, restores existing function or pragma target options, processes comma-separated attributes, reapplies a `target_version` attribute after `target` attributes when both are present, calls the override machinery to rebuild dependent state, stores a new target option node on the function, then restores the original global options. Attribute parsing supports `+extension` strings directly, `no-` forms for allowed attributes, custom handlers for `arch=`, `cpu=`, `tune=`, and branch protection, and generic option machinery for masks, booleans, and enums.

Function multiversioning parses semicolon-separated feature strings, where the first component is a `+`-separated feature list and later components can include `priority=N`. Feature masks use `aarch64_fmv_feature_data` priority order. Dispatcher creation builds an IFUNC resolver with `(uint64_t, const __ifunc_arg_t *)` parameters, emits a call to `__init_cpu_features_resolver`, reads `__aarch64_cpu_features.features`, inverts that mask, and then emits a chain of feature tests in reverse version order. Each non-default condition returns the address of the version when the inverted feature mask shows no missing bits; the default version returns unconditionally.

Inlining compatibility first requires callee ISA and assembler ISA flags to be subsets of the caller's flags, ignoring ISA mode bits. It then checks PSTATE.SM compatibility using IPA target info when available, rejects incompatible ZA/ZT0 state or clobbers, allows non-strict-align callees into strict-align callers, lets architecturally compatible `always_inline` callees bypass later tuning/code-model checks, and otherwise compares code model, TLS dialect, erratum tri-bools, leaf-frame-pointer tri-bool, and tuning override strings.

Varargs control flow splits by ABI. Windows Arm64 uses a pointer-based `va_list` and initializes it from `nextarg` adjusted by saved GPR varargs size. AAPCS64 builds a five-field `struct __va_list`, initializes stack, GPR top, vector top, and negative offsets in `va_start`, gimplifies `va_arg` by choosing either the GPR or vector save area based on `aarch64_vfp_is_call_or_return_candidate`, falls back to the stack when offsets are exhausted, performs double-word and endian adjustments, and reconstructs HFAs/HVAs element-by-element from the vector save area. Incoming varargs setup saves remaining argument registers into frame memory and records saved sizes in `cfun->machine->frame`.

AAPCS64 call/return classification recursively tests scalar FP, decimal FP, FP8, short vectors, complex FP, arrays, records, and unions. `aapcs_vfp_sub_candidate` returns homogeneous aggregate element counts or `-1`, records PSABI warning flags for historical empty-field and zero-width-bitfield changes, and can simulate old behavior when passed a null warning pointer. `aarch64_vfp_is_call_or_return_candidate` uses this result to decide FP/SIMD register passing and emits at most one PSABI note per main type UID.

SIMD/SVE immediate validation normalizes constants into repeated little-endian byte patterns, adjusts Advanced SIMD big-endian lane order, chooses element or SVE container integer modes, tries FP FMOV encodings, then tests SVE DUP/DUPM or Advanced SIMD MOV/MVN/bitmask encodings according to the requested operation. Predicate immediates accept encoded PTRUE constants, all-zero predicates, and partial PTRUE patterns detected from predicate bit builders.

## State and Data Mutations

- `aarch64_tune_params`, `aarch64_tune`, `selected_arch`, `selected_tune`, `aarch64_sve_vg`, `aarch64_cmodel`, `aarch64_tls_size`, `aarch64_tpidr_register`, and related global option-derived state are set or recomputed by override functions.
- `aarch64_asm_isa_flags` and derived ISA flags are updated through `aarch64_set_asm_isa_flags`, including function-local ISA mode changes in `aarch64_set_current_function`.
- Branch protection globals are mutated by handler callbacks: `aarch_ra_sign_scope`, `aarch64_ra_sign_key`, `aarch_enable_bti`, and `aarch64_enable_gcs`.
- SLS state is stored in static `aarch64_sls_hardening`.
- `aarch64_previous_fndecl` caches the last function for `TARGET_SET_CURRENT_FUNCTION`; it is reset by `aarch64_reset_previous_fndecl`.
- `TREE_TARGET_GLOBALS` on target option nodes is restored or populated by `aarch64_save_restore_target_globals`.
- Function declarations receive `DECL_FUNCTION_SPECIFIC_TARGET` and sometimes `DECL_FUNCTION_SPECIFIC_OPTIMIZATION` nodes during target and target-version attribute validation.
- `aarch64_vector_costs` instances mutate local accumulated state: `m_ops`, `m_sve_gather_scatter_init_cost`, `m_stores_to_vector_load_decl`, `m_stp_sequence_cost`, `m_unrolled_advsimd_*`, `m_num_vector_iterations`, `m_loop_fully_scalar_dup`, duplicate statement counters, body/prologue costs, and suggested unroll factor.
- `cfun->machine->vector_load_decls` is read to detect vector-load initialization patterns; `cfun->machine->frame` varargs save sizes and `cfun->va_list_gpr_size`/`va_list_fpr_size` drive varargs setup.
- `function_abis[ARM_PCS_TLSDESC]` is lazily initialized by `aarch64_tlsdesc_abi_id`.
- `ms_va_list_type_node`, `va_list_type`, `va_list_gpr_counter_field`, and `va_list_fpr_counter_field` are initialized while building builtin `va_list` types.
- Register allocation globals `fixed_regs`, `call_used_regs`, and `operand_reg_set` are updated by `aarch64_conditional_register_usage`.
- FMV resolver generation creates and mutates tree declarations, cgraph nodes, attributes, basic blocks, gimple sequences, edges, temporary vars, aliases, and assembler names.
- `aarch64_update_ipa_fn_target_info` mutates IPA summary bits for SM-fixed statements and ZA/ZT0 clobbers.
- Final prescan writes a `nop` directly to `asm_out_file` when the Cortex-A53 835769 workaround applies.

## Dependencies

This chunk depends on AArch64 builtin namespaces and helpers defined elsewhere, especially `aarch64_general_*`, `aarch64_sve::*`, builtin class constants, and generated RTL patterns such as `gen_aarch64_rsqrte`, `gen_aarch64_rsqrts`, `gen_aarch64_frecpe`, `gen_aarch64_frecps`, `gen_aarch64_pred`, and `gen_cond`.

The vectorizer cost code depends on GCC vectorizer data structures and helpers: `vec_info`, `loop_vec_info`, `stmt_vec_info`, `slp_tree`, `vect_cost_for_stmt`, `vect_cost_model_location`, `STMT_VINFO_*`, `SLP_TREE_*`, `DR_*`, `vect_*` predicates, `vector_costs`, `record_stmt_cost`, `vect_vf_for_cost`, reduction info helpers, and dump infrastructure. It also depends on AArch64 tuning data structures such as `cpu_vector_cost`, `simd_vec_cost`, `sve_vec_cost`, `aarch64_vec_issue_info`, and named Neoverse issue models.

Target option handling depends on option-generated globals and GCC option APIs: `global_options`, `global_options_set`, `cl_target_option_save/restore`, `build_target_option_node`, `build_optimization_node`, `SET_OPTION_IF_UNSET`, `generate_option`, `set_option`, `opt_enum_arg_to_value`, `aarch64_handle_option`, target feature parsers, and target branch-protection validation.

Function multiversioning depends on `config/aarch64/aarch64-option-extensions.def`, `feature_deps::fmv_deps_*`, cgraph function-version metadata, IFUNC support in `targetm.has_ifunc_p`, CPU feature runtime symbols `__init_cpu_features_resolver` and `__aarch64_cpu_features`, and GCC tree/gimple/cfg construction APIs.

ABI and varargs code depends on AAPCS64 constants and helpers: `CUMULATIVE_ARGS`, `aarch64_function_arg_advance`, `aarch64_function_arg_alignment`, `aarch64_vfp_is_call_or_return_candidate`, register counts, `pass_va_arg_by_reference`, `BLOCK_REG_PADDING`, `virtual_incoming_args_rtx`, frame memory helpers, and alias sets.

Mode and immediate logic depends on AArch64 vector classification helpers, SVE predicate utilities, poly-int APIs, `simd_immediate_info`, RTL constant/vector builders, `native_encode_rtx`, `real_from_target`, `aarch64_bitmask_imm`, and target feature predicates like `TARGET_SVE`, `TARGET_SIMD`, `TARGET_SVE2`, `TARGET_SHA3`, and `TARGET_FP_F16INST`.

## Risks and Edge Cases

- The chunk starts after the beginning of the builtin gimple folding function; the local definitions of `new_stmt`, `subcode`, `stmt`, and `gsi` are outside the range.
- Approximate sqrt/division intentionally depend on unsafe math, finite math, no trapping math, tuning flags, and size optimization. A small gating change could alter IEEE-visible behavior or code-size choices.
- SVE approximate sqrt uses predicate masks to avoid zero-input NaNs; scalar/vector non-SVE code uses integer subregs and masks. Mode mismatches here would be correctness-sensitive.
- Vector rotate expansion assumes pseudos can still be created. Reaching it after reload would violate the explicit assertion.
- The vector cost model is heuristic-heavy. It encodes target-specific assumptions about Neoverse rename pressure, SVE predicate overhead, LD/ST pair formation, gather/scatter expansion, multiply-add fusion, boolean compare fusion, and Advanced SIMD versus SVE tie-breaking.
- `aarch64_vector_costs::add_stmt_cost` decrements `count` for store element extractions and rewrites promote/demote counts based on prior state. Bad ordering or reused cost objects could distort costs.
- `aarch64_possible_by_lane_insn_p` is explicitly probabilistic and follows immediate uses. It can under- or over-estimate by-lane opportunities, especially after reassociation.
- Target option parsing mutates global option state while validating attributes and pragmas. The save/restore discipline is critical; missing restoration would leak target settings across functions.
- `aarch64_override_options_internal` caches JSON tuning parameters in static state and parses the user-provided CPU JSON only once per program execution. Changing inputs after the first parse would not be reflected.
- Branch protection and SLS parsing use global state and currently only global SLS settings. Per-function behavior is intentionally not supported here.
- `aarch64_set_current_function` can rebuild function-specific target and optimization nodes when function type attributes imply a different ISA mode. This path mutates the function declaration while compiling it.
- FMV feature masks use a 64-bit mask; adding more than 64 FMV features would require redesign. Priority ordering also depends on table order in `aarch64-option-extensions.def`.
- IFUNC dispatcher conditions use an inverted CPU feature mask. The condition is easy to misread: a version is selected when `(missing_features & required_features) == 0`.
- `aarch64_same_function_versions` accepts a redeclaration without explicit priority as inheriting the old priority, but reports inconsistent explicit nonzero priority values. Merged declaration behavior depends on this convention.
- Inlining rules use IPA summaries conservatively: absence of positive proof means the callee might have target-sensitive properties or clobbers. This avoids invalid inlining but can block profitable cases.
- Symbol classification has code-model-specific offset caps and PIC/GOT behavior. Incorrect classification can cause out-of-range addressing or unnecessary constant-pool/GOT materialization.
- AAPCS64 HFA/HVA classification intentionally emits PSABI notes for historical behavior changes. Suppressing or duplicating these checks could alter user-visible diagnostics.
- `aarch64_gimplify_va_arg_expr` combines register-save offsets, stack fallback, endianness padding, and homogeneous aggregate reconstruction; all are ABI-sensitive and high risk.
- Big-endian handling appears in SVE vector bits, vector immediate byte layout, Advanced SIMD series reversal, and low-lane FMOV handling. These are easy cross-cutting regressions.
- Cortex-A53 erratum logic relies on `recog_data` and restores recog state after looking at the previous instruction. Forgetting this would corrupt later operand queries.
- The line range ends immediately after the initial assertion in `aarch64_mask_from_zextract_ops`; behavior and dependencies of that helper are unresolved in this chunk.

## Unresolved Cross-Chunk References

- The full builtin gimple folding function that ends at lines 16848-16860 begins before this chunk.
- Declarations of many classes, enums, global variables, and tuning tables used here are outside the range, including vector issue/cost structs, `aarch64_tune_params`, `aarch64_asm_isa_flags`, `aarch64_sve_vg`, feature flags, builtin constants, and branch-protection types.
- Definitions of `aarch64_general_*`, `aarch64_sve::*`, target feature parsers, branch-protection parser, JSON tuning loader, tune parameter printers, and many vectorizer predicates are outside this chunk.
- The generated and table-driven FMV feature list comes from `config/aarch64/aarch64-option-extensions.def`, included inside this range but defined elsewhere.
- Runtime CPU feature symbols and resolver ABI details are referenced but not defined here.
- `aarch64_function_arg_alignment`, `aarch64_function_arg_advance`, `num_pcs_arg_regs`, `get_pcs_arg_reg`, and other call ABI helpers are outside this chunk.
- The body of `aarch64_mask_from_zextract_ops` continues after line 24939 and must be covered by the next chunk.


### chunk_5ad6f29bec1d_0004 lines 24940-33421

# Chunk Research: chunk_5ad6f29bec1d_0004

Source path: `sources/gcc/gcc/config/aarch64/aarch64.cc`
Line range: 24940-33421

## Scope

This chunk covers a large late section of the AArch64 GCC backend. It begins at the tail of vector/SVE immediate operand helpers and then implements SIMD/SVE vector initialization, vector permutation expansion, SVE comparisons, memory block expansion, atomics, load/store-pair peephole helpers, target hooks for modes and attributes, SIMD clone ABI support, memory tagging, straight-line-speculation thunks, register allocation ordering, SME/ZA mode switching, system-register validation, CRC PMULL expansion, floating-point spaceship expansion, target clone version validation, and the beginning of target-specific selftests.

The chunk is mostly backend implementation code rather than one public library API. Its visible APIs are GCC target hooks, `aarch64_*` helpers called by AArch64 `.md` patterns, and one RTL pass constructor.

## APIs and Entry Points

Vector and operand helpers include `aarch64_mov_operand_p`, `aarch64_gen_shareable_zero`, `aarch64_split_simd_shift_p`, `aarch64_simd_gen_const_vector_dup`, `aarch64_simd_scalar_immediate_valid_for_move`, lane and half-vector mask helpers, SVE memory operand predicates for `LD1R`, `LD1RQ`, `LD1RO`, `LDFF1`, `LDNF1`, `LDR/STR`, prefetch, and SVE struct memory, plus `aarch64_sme_ldr_vnum_offset_p`.

Vector construction and permutation entry points include `aarch64_expand_vector_init`, `aarch64_sve_expand_vector_init`, `aarch64_sve_expand_vector_init_subvector`, `aarch64_prepare_sve_int_fma`, `aarch64_prepare_sve_cond_int_fma`, `aarch64_expand_vec_perm`, `aarch64_expand_sve_vec_perm`, `aarch64_vectorize_vec_perm_const`, `aarch64_reverse_mask`, `aarch64_expand_sve_vec_cmp_int`, and `aarch64_expand_sve_vec_cmp_float`.

Atomic and memory expansion APIs include `aarch64_atomic_ool_func`, `aarch64_expand_compare_and_swap`, `aarch64_split_compare_and_swap`, `aarch64_split_atomic_op`, `aarch64_expand_cpymem_mops`, `aarch64_expand_cpymem`, `aarch64_expand_setmem`, and `aarch64_split_dimode_const_store`.

Assembly/output and target hook implementations include `aarch64_asm_preferred_eh_data_format`, `aarch64_declare_function_name`, patchable-function entry emission, alias/external variant PCS output, file-start/end hooks, CFI hooks, `aarch64_output_simd_imm` and wrappers, SVE immediate output, indirect branch/call output, thread-pointer load output, and target capability hooks for vector alignment, misalignment, modes, scalar modes, floating modes, excess precision, `_BitInt`, speculation-safe values, SIMD clones, type attributes, invalid operations, and multilib ABI naming.

SME and mode-switching entry points include `aarch64_optimize_mode_switching`, target mode hooks for SME local state and ZA save-buffer state, `aarch64_md_asm_adjust`, `make_pass_switch_pstate_sm`, and helpers that insert PSTATE.SM switches around calls, landing pads, and nonlocal gotos.

Other exported helpers include system-register validation and retrieval (`aarch64_is_implem_def_reg`, `aarch64_valid_sysreg_name_p`, `aarch64_retrieve_sysreg`), builtin diagnostic reporters in namespace `aarch64`, CRC expansion with PMULL, floating-point spaceship expansion, target-clone version checking, and selftest functions under `CHECKING_P`.

## Control Flow

SIMD move validation first handles symbolic `HIGH`, integer constants, vector constants, GOT/symbol references, SVE `cnt`/`rdvl`, SME `rdsvl`, and tiny absolute symbols. Predicate vector constants are canonicalized before RA to `VNx16BI` where required. Shared-zero creation caches a constant-producing insn in `cfun->machine->advsimd_zero_insn` at function entry.

Advanced SIMD vector initialization chooses between direct constant moves, `DUP`, constant-pool loads, vector concatenation, lane insertion, pair-lane loads, and a recursive even/odd split followed by `ZIP1`. The top-level `aarch64_expand_vector_init` cost-compares the recursive ZIP sequence against a fallback lane-insertion sequence and emits the cheaper one. The SVE initializer has its own heuristics for trailing constants, leading constants via reverse, long runs of the same element, recursive even/odd subdivision, and final `INSR` insertion.

Vector permutation uses a descriptor `expand_vec_perm_d` and a prioritized recognizer chain. It tries local/global reverses, `EXT`, duplicate, `ZIP`, `UZP`, zero-vector `AND`, `TRN`, SVE `SEL`, lane `INS`, SVE2.1 hybrid-VLA block operations, re-encoding to wider element modes, and finally Advanced SIMD or SVE `TBL`. Variable permutations normalize selector indices for wrapping semantics and big-endian lane numbering before emitting table lookups.

SVE comparison expansion maps integer compares through `aarch64_sve_emit_int_cmp`. Floating compares build predicate-mode `UNSPEC_COND_*` RTL and handles unordered/ordered variants by combining or inverting native comparisons. Trapping math affects whether unordered comparisons are materialized separately to preserve exception behavior.

Atomic expansion chooses among LSE instructions, out-of-line libatomic helper calls, or LL/SC loops. Compare-and-swap promotes mismatched acquire/release memory models to preserve acquire semantics, handles QI/HI result widening, emits special strong-zero loops, and has a special TImode mismatch path because 128-bit `LDAXP` is not atomic unless the paired store succeeds. Generic atomic operations split into exclusive-load, operation, exclusive-store retry loops, with final barriers for legacy `__sync` models.

`cpymem`/`setmem` expansion uses MOPS for variable-size, strict-alignment, or large operations when available. Otherwise it emits bounded inline loads/stores using the largest safe integer or vector modes, with overlapping trailing unaligned accesses when allowed. `memmove` emits loads before stores to avoid overwrite hazards; `memcpy` may interleave batches.

Load/store-pair peephole support validates consecutive addresses, volatility, register overlap, register class compatibility, pair-operand encodability, and tuning policy before generating `LDP/STP`. The adjusted-offset path sorts four accesses by address, creates a scratch base, checks pair ranges and alignment, then emits two pair instructions.

SME mode switching is split between generic mode-switch hooks and a later RTL pass. The mode hooks model whether a ZA save buffer exists and whether local SME state is active, inactive for caller/local state, saved for an exception handler, off, or unknown. Backpropagation forces unknown states to become concrete before transitions. `aarch64_mode_emit` generates the transition sequence, detects hard-register clobbers in it, saves live clobbered GPRs/NZCV to pseudos, emits the transition, then restores. `pass_switch_pstate_sm` scans basic blocks after calls/EH/nonlocal-goto information is available, inserts PSTATE.SM switches around calls and abnormal edges, and splits blocks that gained instructions.

System register validation first looks up known register metadata, then accepts implementation-defined names of the form `sN_M_cX_cY_Z`. Retrieval rejects invalid read/write directions, missing 128-bit support when requested, and registers gated off by current ISA flags.

## State and Data Structures

Most persistent state lives in GCC globals and function state: `cfun`, `cfun->machine`, `crtl`, `targetm`, `asm_out_file`, `aarch64_tune_params`, `aarch64_isa_flags`, `aarch64_asm_isa_flags`, selected architecture/tune options, and feature macros such as `TARGET_SVE`, `TARGET_SIMD`, `TARGET_MOPS`, `TARGET_LSE`, `TARGET_MEMTAG`, `TARGET_STREAMING`, and `TARGET_STREAMING_COMPATIBLE`.

The chunk introduces or uses local state structures such as `expand_vec_perm_d`, `atomic_ool_names`, arrays of out-of-line atomic helper names, SLS thunk tables (`aarch64_sls_shared_thunks`, `aarch64_sls_shared_thunks_needed`, `indirect_symbol_names`), and static strings that cache the last emitted `.arch` and `.tune`.

Mode-switching state is represented by `aarch64_mode_entity`, `aarch64_tristate_mode`, and `aarch64_local_sme_state`. The code relies on DF liveness (`df_regs_ever_live_p`, `df_get_live_in`, `HARD_REG_SET`) and special registers such as `ZA_REGNUM`, `ZT0_REGNUM`, `SME_STATE_REGNUM`, `TPIDR2_EL0`, `CC_REGNUM`, `IP0_REGNUM`, predicate registers, and vector registers.

Memory tagging state is driven by sanitizer settings and constants `AARCH64_MEMTAG_GRANULE_SIZE` and `AARCH64_MEMTAG_TAG_BITSIZE`. Tagging expansion tracks base, tagged pointer, byte size, per-granule iteration count, and whether the operation can be unrolled using `STG/ST2G` or must use a loop.

## Dependencies

This code depends on earlier AArch64 helpers in the same file for symbol classification, immediate validation, address classification, lane/endian macros, mode classification, SVE predicate construction, PSTATE/SME register-save helpers, frame state, ABI attributes, and target feature parsing. Important unresolved local callers/callees include `aarch64_classify_address`, `aarch64_simd_valid_mov_imm`, `aarch64_simd_valid_imm`, `aarch64_sve_emit_int_cmp`, `aarch64_sve_fp_pred`, `aarch64_get_asm_isa_flags`, `aarch64_get_arch_string_for_assembler`, `aarch64_fndecl_abi`, `aarch64_fntype_pstate_sm`, `aarch64_cfun_has_state`, and TPIDR2/ZA/ZT0 save-restore helpers.

It also depends heavily on generated instruction-recognition APIs from AArch64 machine descriptions: `gen_aarch64_*`, `code_for_*`, `CODE_FOR_*`, `optab_handler`, `GEN_FCN`, `gen_vcond_mask`, and many `UNSPEC`/`UNSPECV` codes. Changes in `.md` pattern names, predicates, or operand ordering directly affect these helpers.

Generic GCC infrastructure dependencies include RTL constructors and emitters, optabs, tree attributes, diagnostics, target hooks, alias/ELF assembly macros, libfunc registration, cgraph SIMD clone metadata, vector builder APIs, poly-int arithmetic, DF analysis, basic-block utilities, scheduling attributes, memory model helpers, and selftest support.

External architectural dependencies include AArch64 ABI rules for variant PCS, SVE/SME state semantics, MTE memory tagging instructions, MOPS copy/set instructions, LSE atomics, PMULL CRC math, SLS mitigation barriers, BTI/PAC/GCS GNU or AEABI note emission, and DWARF VG polynomial encoding.

## Risks and Fragile Areas

Endian handling is a recurring risk. The chunk has separate big-endian corrections for Advanced SIMD lane numbering, vector initialization, TBL selectors, reverse masks, and mode compatibility, while SVE deliberately avoids some Advanced-SIMD corrections. Mixing those paths can silently corrupt lane order.

Vector init and vec_perm heuristics are cost and pattern sensitive. Some paths emit test sequences for costing, rely on `get_last_insn` not changing in testing mode, or assume only certain vector sizes and modes. Small changes to cost models, available optabs, or mode compatibility can change codegen quality or legality.

Atomic code is correctness-sensitive around memory models and TImode LL/SC behavior. The special acquire/release promotion, `__sync` final barriers, strong-zero loop, and TImode mismatch store-back are all architectural constraints rather than optional optimizations.

SME state transitions are high risk. The mode lattice, backpropagation, liveness-dependent ACTIVE_LIVE/ACTIVE_DEAD distinction, lazy TPIDR2 save buffer, exception-handler state, inline asm ZA/ZT0 modeling, and PSTATE.SM call switching must agree with ABI semantics. The code explicitly emits `sorry` for nonlocal gotos or catching non-call exceptions in unsupported SME cases.

Memory tagging expansion assumes size alignment to 16-byte granules and depends on address predicates for unrolled stores. Incorrect offset range checks or loop setup could produce invalid `STG/ST2G` addressing or under-tag memory.

SLS thunk emission depends on section switching and CFI boundaries. The function-thunk path saves/restores the current section to avoid mismatched `.cfi_startproc`/`.cfi_endproc`, and shared thunks use conservative barriers so that stubs can be used by any function in the translation unit.

Assembly output helpers often return pointers to static buffers. They are suitable for GCC's template emission style but are not reentrant general-purpose formatting APIs.

Several diagnostic hooks intentionally reject operations on `svbool_t`, GNU/SVE vector mixes, and `mfloat8_t`. These are user-visible language diagnostics, so wording and exact rejection conditions are compatibility-sensitive.

## Unresolved Cross-Chunk References

The line range starts immediately after `aarch64_mask_from_zextract_ops`; its caller context and surrounding immediate predicates are in the previous chunk.

Most predicates and support routines called here are defined earlier in `aarch64.cc`, including vector mode classification, SVE/SME immediate parsing, address classification, ABI attribute interpretation, compare generation, PSTATE.SM primitive switching, and TPIDR2/ZA/ZT0 save-restore helpers.

Generated AArch64 `.md` patterns are outside this source file. Full verification of operand ordering and legality for emitted instructions such as `gen_aarch64_sve_revbhw`, `gen_aarch64_compare_and_swap_lse`, `gen_aarch64_store_exclusive_pair`, MTE `addg/irg/gmi`, and SME mode instructions requires the machine-description files.

The target hook registration table appears after this chunk. This report identifies hook implementations, but the exact macro assignments and which hooks are enabled for this backend are resolved later in the file.

Selftests continue beyond line 33421. This chunk only includes the RTL-loader test and the beginning of `aarch64_test_fractional_cost`; sysreg, SVE folding, JSON tuning tests, and selftest registration are outside the requested range.


### chunk_b0382a23691a_0005 lines 33422-34299

# Chunk Research: chunk_b0382a23691a_0005

Source path: `sources/gcc/gcc/config/aarch64/aarch64.cc`
Line range: 33422-34299

## Scope

This chunk covers the tail of the AArch64 target-specific selftest block and the complete final target hook binding table for `aarch64.cc`. The slice starts in the middle of `selftest::aarch64_test_fractional_cost`, defines two additional selftests, registers all AArch64 selftests through `TARGET_RUN_TARGET_SELFTESTS` under `CHECKING_P`, maps many GCC target hooks to AArch64 implementations or generic hooks, instantiates `struct gcc_target targetm = TARGET_INITIALIZER`, and includes the generated GC metadata header `gt-aarch64.h`.

The chunk is mostly integration code rather than algorithm implementation: it connects functions and constants defined elsewhere in this file or GCC core headers to GCC's `targetm` hook structure.

## APIs And Hook Bindings

- `selftest::aarch64_test_fractional_cost()` is already open when the chunk begins. Visible assertions validate `fractional_cost` comparison operators against other `fractional_cost` values and integer literals, plus `ceil()` saturation behavior near `uint32_t` limits and `as_double()`.
- `selftest::aarch64_test_sysreg_encoding_clashes()` builds a `hash_map<nofree_string_hash, std::vector<const sysreg_t*>>` from `aarch64_sysregs` encodings and asserts that duplicate encodings differ by either `properties` or `arch_reqs`.
- `selftest::aarch64_test_sve_folding()` enables SVE with `aarch64_target_switcher`, validates tree folding for polynomial `BIT_NOT_EXPR`, then checks RTL simplification and lowpart extraction for predicate-vector `AND`, `IOR`, and `XOR` operations involving `VNx16BImode` constants and smaller predicate modes.
- `extern void aarch64_json_tunings_tests();` declares an external selftest provider, presumably generated or implemented in another tuning-related translation unit.
- `selftest::aarch64_run_selftests()` is the AArch64 selftest dispatcher. It calls `aarch64_test_loading_full_dump`, the visible `fractional_cost`, sysreg clash, and SVE folding tests, then `aarch64_json_tunings_tests`.
- `TARGET_RUN_TARGET_SELFTESTS` is defined as `selftest::aarch64_run_selftests` only when `CHECKING_P` is enabled.
- `struct gcc_target targetm = TARGET_INITIALIZER;` materializes the target hook table after all `TARGET_*` macro overrides in this file are in place.

The hook macro table binds AArch64 functions into broad GCC subsystems:

- Assembly output and object-format hooks: file start/end, MI thunks, trampolines, aligned data directives, PECOFF unaligned directives, patchable entries, CFI output, operand/address printing, address constants, and function epilogue thunk emission.
- ABI and calling convention hooks: varargs and VA-list construction, argument classification and advancement, raw argument/result modes, sibling-call eligibility, return value layout, structure returns, strict argument naming, callee ABI, custom function descriptors, shadow call stack availability, and multilib ABI naming.
- Type, language, and built-in hooks: builtin declarations/expansion/folding, C mode suffix handling, excess precision, `_BitInt` type info, floating type modes, mangling, invalid conversion/operator diagnostics, type-context verification, component type and declaration attribute merging, function type ABI, and SIMD clone hooks.
- Register allocation, reload, prologue/epilogue, and scheduling hooks: frame pointer and elimination decisions, conditional register usage, class sizing, reload class and secondary reloads, register/memory move costs, shrink wrapping, trampoline init, hard-register mode predicates, pressure classes, early rematerialization modes, extra live-on-entry state, late prologue/epilogue use, scheduler dispatch/issue/speculation/fusion hooks, and doloop eligibility.
- Vectorization and mode hooks: supported vector and array modes, vector misalignment, vector costs, preferred SIMD modes, autovectorization modes, vector type compatibility, vector alignment/reachability, permutation support, related vector modes, mask modes, conditional/empty-mask costs, preferred else values, and division lowering preference.
- Target option and function multiversioning hooks: option override/restore/print/attribute validation, version-attribute validation, current-function target setup, target clone validation, version priority comparison, cross-version resolvability, dispatcher generation, dispatcher lookup, and assembler-name mangling.
- Sanitizer, memory tagging, stack clash, and security hooks: ASan shadow offset, stack protector guard, stack clash alloca probe range, speculation-safe values, memory-tag address/tag operations, function descriptors, SLS BLR thunks, and shadow call stack support.

## Control Flow

- Selftests execute only in checking builds. `TARGET_RUN_TARGET_SELFTESTS` points GCC's selftest harness at `selftest::aarch64_run_selftests`, which runs each local test in fixed sequence.
- The visible tail of `aarch64_test_fractional_cost` is straight-line assertion code with no loops. It exercises relational operators, integer interoperability, `ceil()`, saturation behavior, and conversion to `double`.
- `aarch64_test_sysreg_encoding_clashes` has two phases: first it iterates over `aarch64_sysregs` and groups entries by `reg->encoding`; then it iterates over every duplicate group and checks every pair in that group. The nested pairwise loop enforces that duplicate encodings are not identical in both properties and architecture requirements.
- `aarch64_test_sve_folding` uses RAII-style target switching to make SVE available for the duration of the test. It creates two `VNx16BImode` predicate constants with a lambda, then loops over `VNx8BImode`, `VNx4BImode`, and `VNx2BImode`, building a pseudo register, lowpart subregs, and simplified boolean operations. Each operation is immediately checked by extracting the lowpart result back to the smaller mode.
- After the selftest block closes, control flow is preprocessor-driven. A long sequence of `#undef TARGET_*` and `#define TARGET_* ...` overrides hook defaults before `TARGET_INITIALIZER` expands into the final `targetm` initializer.
- Conditional hook registration depends on target/build macros: `TARGET_PECOFF`, `TARGET_AARCH64_MS_ABI`, `TARGET_BIG_ENDIAN_DEFAULT`, and `CHECKING_P`.

## State And Invariants

- `aarch64_test_sysreg_encoding_clashes` treats `aarch64_sysregs` as a stable table whose `encoding` string is the hash key. For repeated encodings to be valid, the entries must differ by `properties` or by `arch_reqs`; exact duplicates under the same encoding are rejected.
- The sysreg duplicate map stores pointers into the static `aarch64_sysregs` array and does not own the pointed-to data. The `hash_map` key type is `nofree_string_hash`, matching non-owned string storage.
- `aarch64_test_sve_folding` temporarily mutates target feature state through `aarch64_target_switcher`. Correct restoration is delegated to that switcher outside this chunk.
- Predicate-vector simplification invariants are explicit: masks with active low lanes preserve, zero, set to all-ones, or invert smaller predicate lowparts depending on operation and constant pattern.
- The hook table's invariant is ordering-sensitive: all macro overrides must occur before `TARGET_INITIALIZER`. Later overrides would not affect the already-instantiated `targetm`.
- Several hooks are constant policies rather than function pointers: anonymous bitfields affect alignment, C++ guard masks use only the low bit, narrow volatile bitfields are disabled, `TARGET_FLAGS_REGNUM` is `CC_REGNUM`, `TARGET_CALL_FUSAGE_CONTAINS_NON_CALLEE_CLOBBERS` and `TARGET_HAVE_SHADOW_CALL_STACK` are true, struct return registers are omitted, target documentation name is `"AArch64"`, section-anchor limits are `-256` and `4095`, custom function descriptor tag is `4`, and the constant anchor is `0x1000000`.

## Dependencies

- Selftest dependencies include GCC selftest assertion macros, RTL and tree folding APIs, `fractional_cost`, `aarch64_target_switcher`, SVE feature flag `AARCH64_FL_SVE`, `poly_int64`, scalar and vector machine modes, `rtx_vector_builder`, `lowpart_subreg`, RTL simplifiers, and global RTL constants such as `const0_rtx`, `const1_rtx`, `CONST0_RTX`, and `CONSTM1_RTX`.
- Sysreg clash testing depends on `aarch64_sysregs`, `sysreg_t`, `ARRAY_SIZE`, `hash_map`, `nofree_string_hash`, and `std::vector`. The comment states that the table is imported from `aarch64-sys-reg.def`.
- The final hook table depends on GCC target hook macro definitions and `TARGET_INITIALIZER`, normally provided by target/core headers included earlier in the file.
- Nearly every AArch64 hook target named here is implemented elsewhere in `aarch64.cc` or related AArch64 source files. This chunk binds them but generally does not define their behavior.
- `gt-aarch64.h` is generated by GCC's gengtype machinery and must be included after declarations needing GC metadata.
- Conditional MS ABI hooks depend on `TARGET_AARCH64_MS_ABI`; non-MS vararg lowering is only bound when that macro is `0`.

## Risks

- Chunk-boundary risk: line 33422 begins mid-function, so the setup for `aarch64_test_fractional_cost` and earlier arithmetic assertions are outside this chunk. The selftest dispatcher also calls `aarch64_test_loading_full_dump`, whose implementation is outside the requested range.
- Pairwise sysreg checking is quadratic in the number of entries sharing an encoding. The table is expected to keep duplicate groups small; large accidental duplicate groups would slow checking builds.
- The sysreg test allows duplicate encodings if either `properties` or `arch_reqs` differ. If two entries differ in irrelevant flags but remain semantically ambiguous to later lookup code, this test would not catch that ambiguity.
- SVE folding checks rely on exact RTL canonicalization by `simplify_gen_binary` and `lowpart_subreg`. A legitimate canonical-form change elsewhere could break the selftest even if generated code remains equivalent.
- Hook wiring is fragile because mistakes are compile-time valid when signatures match but behaviorally broad. A wrong hook binding can affect ABI, code generation, optimization, diagnostics, sanitizers, or debug info across the whole AArch64 backend.
- Duplicate macro definitions are visible for `TARGET_INVALID_UNARY_OP`; this is harmless because both definitions bind to `aarch64_invalid_unary_op`, but it is a maintenance smell and could hide future accidental divergence.
- Conditional hook sets must stay aligned with platform ABI macros. In particular, VA-list and varargs hooks differ between MS ABI and non-MS ABI builds.
- Constants such as section-anchor bounds, function descriptor bit, shadow call stack availability, and `TARGET_CONST_ANCHOR` encode ABI or code-generation assumptions that are not justified locally in this chunk.

## Unresolved Cross-Chunk References

- `aarch64_test_fractional_cost` begins at line 33395; its setup and first arithmetic assertions are in the previous chunk.
- `aarch64_test_loading_full_dump`, called by `aarch64_run_selftests`, is defined before this chunk.
- `fractional_cost` itself, including operator semantics, saturation rules, and `ceil()`/`as_double()` implementations, is defined outside this chunk.
- `aarch64_sysregs`, `sysreg_t`, and the source data in `aarch64-sys-reg.def` are outside this chunk and are needed to judge the sysreg duplicate policy.
- `aarch64_target_switcher`, SVE mode definitions, and the RTL/tree simplification implementations used by `aarch64_test_sve_folding` are outside this chunk.
- `aarch64_json_tunings_tests` is only declared here; its definition and generated tuning data are elsewhere.
- All functions referenced by `TARGET_*` hook macros, from `aarch64_stack_protect_guard` through `aarch64_mangle_decl_assembler_name`, are cross-chunk dependencies unless they were defined in earlier portions of `aarch64.cc` or other AArch64 files.
- The concrete layout of `struct gcc_target`, the default hook values, and the expansion of `TARGET_INITIALIZER` are defined in GCC core headers outside this chunk.
- The generated `gt-aarch64.h` include is outside the source file text and depends on build-time generation.

