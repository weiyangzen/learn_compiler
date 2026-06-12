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
