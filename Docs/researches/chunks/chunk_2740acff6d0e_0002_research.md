# Chunk Research: chunk_2740acff6d0e_0002

Source path: `sources/gcc/gcc/config/ia64/ia64.cc`  
Line range: 8994-12014

## Scope And Role

This chunk is the final large slice of the IA-64 GCC target implementation. It starts at the tail of the bundling helper `get_max_pos`, contains the final scheduling/bundling machinery, machine-dependent RTL reorg, IA-64 unwind directive emission, builtins and libfunc setup, ABI/section/profiling/type hooks, vector permutation expansion helpers, and ends by instantiating `targetm` plus including the generated GC header.

The dominant responsibilities are:

- Converting post-reload schedules into IA-64 bundle selectors, nops, and stop bits.
- Emitting IA-64-specific unwind, exception, predicate relation, profiling, and thunk assembly.
- Defining IA-64 machine builtins, extended floating types, libfunc naming, small-data placement, and mode support.
- Expanding fixed vector permutations for the IA-64 vector modes supported by this backend.

## APIs And Hooks

Visible scheduling and bundling helpers:

- `get_max_pos(state_t state)`: only the tail is visible in this chunk. It returns the highest reserved position unit among `pos_1` through `pos_6`, or zero if none.
- `get_template(state_t state, int pos)`: maps DFA state reservations for position `3` or `6` into IA-64 bundle template codes. The search prefers non-F templates before F templates to avoid unnecessary F-unit nops.
- `important_for_bundling_p(rtx_insn *insn)`: filters real insns whose Itanium class is not ignored and whose pattern is not `USE` or `CLOBBER`.
- `get_next_important_insn(rtx_insn *insn, rtx_insn *tail)`: scans forward to the next bundling-relevant insn before `tail`.
- `unknown_for_bundling_p(rtx_insn *insn)`: detects important insns with `ITANIUM_CLASS_UNKNOWN`, mainly for asm-like scheduling constraints.
- `ia64_add_bundle_selector_before(int template0, rtx_insn *insn)`: inserts a generated bundle selector before an insn and, for `.mbb`/`.bbb` target unwind bundles, propagates EH-region notes from calls to following nops when needed.
- `bundling(FILE *dump, int verbose, rtx_insn *prev_head_insn, rtx_insn *tail)`: performs the dynamic-programming bundle selection pass over one scheduled block or EBB.
- `ia64_sched_finish(FILE *dump, int sched_verbose)`: post-reload scheduler finish hook; emits final stop bits and runs bundling.
- `final_emit_insn_group_barriers(FILE *dump)`: inserts final group barriers into scheduled code.
- `ia64_first_cycle_multipass_dfa_lookahead()`, `ia64_init_dfa_pre_cycle_insn()`, and `ia64_dfa_pre_cycle_insn()`: scheduler DFA support.
- `ia64_st_address_bypass_p`, `ia64_ld_address_bypass_p`, and `ia64_produce_address_p`: recognizer/scheduler predicates for address-production bypass handling.
- `ia64_reorg()`: main machine-dependent RTL reorganization hook.

Visible assembly, unwind, ABI, and target hooks:

- `emit_predicate_relation_info()`: emits predicate mutex pseudo-ops at label-headed basic blocks and protects conditional noreturn calls.
- `ia64_epilogue_uses(int regno)` and `ia64_eh_uses(int regno)`: liveness hooks for epilogue and frame-unwinder-visible registers.
- `ia64_in_small_data_p(const_tree exp)`, `ia64_select_rtx_section`, and `ia64_section_type_flags`: small-data and section classification hooks.
- `process_epilogue`, `process_cfa_adjust_cfa`, `process_cfa_register`, `process_cfa_offset`, and `ia64_asm_unwind_emit`: emit IA-64 unwind directives from frame-related RTL notes.
- `ia64_asm_emit_except_personality`, `ia64_asm_init_sections`, and `ia64_debug_unwind_info`: exception and unwind hooks.
- `ia64_init_builtins`, `ia64_fold_builtin`, `ia64_expand_builtin`, and `ia64_builtin_decl`: IA-64 builtin type/function registration, folding, expansion, and lookup.
- `ia64_function_arg_padding`, `ia64_asm_output_external`, `ia64_struct_retval_addr_is_first_parm_p`, `ia64_output_mi_thunk`, and `ia64_struct_value_rtx`: ABI-specific argument, external declaration, thunk, and structure-return handling.
- `ia64_init_libfuncs`, `ia64_hpux_init_libfuncs`, `ia64_vms_init_libfuncs`, `ia64_sysv4_init_libfuncs`, `ia64_soft_fp_init_libfuncs`, `ia64_vms_valid_pointer_mode`, `ia64_hpux_reloc_rw_mask`, and `ia64_reloc_rw_mask`: target/subtarget libfunc and relocation policy setup.
- `ia64_scalar_mode_supported_p`, `ia64_vector_mode_supported_p`, `ia64_mangle_type`, `ia64_invalid_conversion`, `ia64_invalid_unary_op`, `ia64_invalid_binary_op`, `ia64_c_mode_for_suffix`, `ia64_c_mode_for_floating_type`, `ia64_get_reg_raw_mode`, `ia64_member_type_forces_blk`, `ia64_hpux_function_section`: language and machine-mode target hooks.
- `ia64_output_function_profiler`, `gen_mcount_func_rtx`, and `ia64_profile_hook`: profiling code generation.
- `ia64_dconst_0_5` and `ia64_dconst_0_375`: lazily construct cached DFmode constants.
- `ia64_can_change_mode_class`: final register-class mode-change predicate.
- `struct gcc_target targetm = TARGET_INITIALIZER`: target hook table instance.

Visible vector expansion helpers:

- `expand_vselect` and `expand_vselect_vconcat`: attempt to emit `vec_select` patterns directly, removing the insn if recognition fails.
- `expand_vec_perm_identity`, `expand_vec_perm_shrp`, `expand_vec_perm_1`, `expand_vec_perm_broadcast`, `expand_vec_perm_interleave_2`, `expand_vec_perm_v4hi_5`, and `ia64_expand_vec_perm_const_1`: layered constant permutation recognizers/expanders.
- `ia64_vectorize_vec_perm_const`: implementation of `TARGET_VECTORIZE_VEC_PERM_CONST`.
- `ia64_expand_vec_setv2sf` and `ia64_expand_vec_perm_even_odd`: helper expanders used by machine description patterns.

## Control Flow

Bundling flow:

1. `ia64_sched_finish` is called after scheduling a BB/EBB. Before reload it returns immediately; after reload it emits final stop bits and invokes `bundling` on the scheduler current region.
2. `bundling` counts insns, enables global `bundling_p`, cleans DFA caches, initializes the bundle-state table, and seeds a zero-cost initial `bundle_state`.
3. It shifts `TImode` cycle marks off ignored insns onto the next important non-barrier insn so scheduler cycle boundaries remain meaningful to bundling.
4. The forward pass walks important insns only. For each prior bundle state, it tries 0, 1, or sometimes 2 nops before the current insn. F, B, L, and S types get the extra two-nop attempt. End-of-bundle filling is forced or allowed when the next important insn is asm-like, absent, or starts a new cycle.
5. Candidate states are de-duplicated by DFA state and instruction index in the hash table created in the previous chunk. Cost, accumulated slots, branch slot deviation, and middle-bundle stops choose the best representative.
6. The best final state must have a completely filled final bundle. Tie-breaking prefers lower cost, fewer accumulated slots, lower branch deviation, and fewer middle-bundle stops.
7. The backward pass walks originators from the best state, reconstructs nops and bundle selectors, queries `get_max_pos`/`get_template`, handles long insns as two slots, skips slot accounting for group barriers, and treats unknown/asm insns as whole-bundle occupants.
8. Under checking, the resulting RTL is rescanned to assert that `middle_bundle_stops` was calculated correctly.
9. The pass frees `index_to_bundle_states`, destroys the bundle state table, resets `bundling_p`, and cleans the DFA cache.

Stop-bit and reorg flow:

- `final_emit_insn_group_barriers` scans the current scheduled region, inserts group barriers before or after appropriate insns, resets dependency tracking at barriers, and honors early-stop-bit placement when enabled.
- `ia64_reorg` recomputes `block_for_insn`, splits insns when not optimizing, optionally runs final scheduling after reload, initializes CPU-unit codes for Itanium 2 or older automata, schedules EBBs or selective scheduling, recomputes alignments, emits remaining group barriers, runs dataflow, appends a `break.f` sequence after a final call for target unwind correctness, emits predicate relation info, optionally runs variable tracking, and finishes the dataflow pass.

Unwind flow:

- `ia64_asm_unwind_emit` first handles basic-block notes to maintain `last_block` and delayed `.copy_state` emission. Non-frame-related notes/insns are ignored.
- `CODE_FOR_alloc` is special: an alloc saving `ar.pfs` emits `.save ar.pfs`; an alloc before a sibling call starts a new prologue and may force epilogue processing.
- Other frame-related insns must carry explicit CFA notes. `REG_CFA_ADJUST_CFA`, `REG_CFA_OFFSET`, and `REG_CFA_REGISTER` dispatch to the corresponding processors. Unsupported frame note kinds are unreachable.
- `process_epilogue` labels/copies unwind state when an epilogue does not occur in the last block, then emits `.restore sp`.

Builtin and libfunc flow:

- `ia64_init_builtins` creates/registers `__fpreg`, `__float80`, and `__float128` types, with HP-UX treating `__float128` as `long double`. Non-HP-UX registers TFmode builtins for inf, huge val, nan, nans, fabs, and copysign, then always registers IA-64 BSP and FLUSHRS builtins.
- `ia64_fold_builtin` constant-folds `__builtin_nanq`/`__builtin_nansq` when the string argument can form a real NaN, then delegates to `SUBTARGET_FOLD_BUILTIN` if present.
- `ia64_expand_builtin` emits RTL for BSP and FLUSHRS, materializes TF infinities through constant memory, and leaves NaN/fabs/copysignq to normal call expansion.
- The libfunc init functions rename division, modulus, TF arithmetic, TF conversion, and TF comparison routines according to HP-UX, SysV4, VMS, or soft-fp conventions.

Vector permutation flow:

- `ia64_vectorize_vec_perm_const` rejects mismatched vector/op modes, forces operands into registers, derives the permutation mask and whether one or both operands are used, then either tests expansion in a temporary sequence or emits the selected expansion.
- `ia64_expand_vec_perm_const_1` tries increasingly specialized strategies: single-insn selection, broadcast patterns, two-stage interleave simplification, and full V4HImode mux-and-merge.
- `expand_vec_perm_interleave_2` detects content patterns that can be prearranged with unpack/mix/shrp-style operations, tests whether the final single-vector remap can be one insn, emits the prearrangement, and then emits the saved remap sequence.

## State

Important global/static state visible or mutated in this chunk:

- Bundling state: `bundling_p`, `index_to_bundle_states`, `stops_p`, `clocks_length`, `ia64_nop`, `temp_dfa_state`, `prev_cycle_state`, `dfa_pre_cycle_insn`, `dfa_stop_insn`, CPU-unit code globals such as `pos_1` through `pos_6`, `_0mii_`, `_1mii_`, and related bundle-template units.
- Scheduler/reorg state: `ia64_final_schedule`, `reload_completed`, `epilogue_completed`, `current_sched_info`, `current_cycle`, and `cfun`/CFG basic-block metadata.
- Unwind state: `last_block`, `need_copy_state`, `cfun->machine->state_num`, `current_frame_info`, and `emitted_frame_related_regs`.
- Builtin and constant caches: `ia64_builtins`, `mcount_func_rtx`, `ia64_dconst_0_5_rtx`, and `ia64_dconst_0_375_rtx`, all GC-tracked where needed.
- ABI/profile state read from target flags: `TARGET_HPUX`, `TARGET_HPUX_LD`, `TARGET_GNU_AS`, `TARGET_ABI_OPEN_VMS`, `TARGET_ILP32`, `TARGET_NO_SDATA`, `TARGET_AUTO_PIC`, `TARGET_NO_PIC`, `TARGET_REG_NAMES`, `TARGET_EARLY_STOP_BITS`, `NO_PROFILE_COUNTERS`, and `flag_pic`.
- Register naming and frame state: `reg_names`, `last_scratch_gr_reg`, `STATIC_CHAIN_REGNUM`, `current_function_decl`, and the hard-register macros for GR/FR/BR/AR/PR registers.

## Dependencies

This chunk depends heavily on earlier definitions in the same file:

- `struct bundle_state`, the bundle-state allocator, hasher, insertion logic, and `issue_nops_and_insn` are defined before this chunk and are directly consumed by `bundling`.
- `ia64_safe_itanium_class`, `ia64_safe_type`, `ia64_single_set`, `ia64_emit_insn_before`, group-barrier dependency tracking, and option initialization are earlier local helpers.
- Frame layout and save-register state come from prologue/epilogue code earlier in the file, especially `current_frame_info`, `find_gr_spill`, `next_scratch_gr_reg`, and generated prologue/restore patterns.
- The machine description must provide generated patterns and attributes such as `gen_bundle_selector`, `gen_insn_group_barrier`, `gen_pre_cycle`, `gen_nop`, `gen_shrp`, `gen_fpack`, `gen_mux1_brcst_qi`, `CODE_FOR_alloc`, `CODE_FOR_nop`, `CODE_FOR_nop_b`, `get_attr_empty`, `get_attr_first_insn`, `ia64_safe_type`, and `ia64_safe_itanium_class`.

External GCC infrastructure dependencies include:

- RTL construction, recognition, instruction emission, dataflow, scheduling, and final output APIs: `emit_insn`, `emit_insn_before`, `emit_insn_after`, `remove_insn`, `recog_memoized`, `state_transition`, `state_reset`, `dfa_clean_insn_cache`, `schedule_ebbs`, `run_selective_scheduling`, `df_analyze`, `final`, and related helpers.
- Target hook infrastructure, builtin/type APIs, optabs/libfunc APIs, C-family string constant extraction, real-value construction, section selection, assembler output, exception/unwind selection, and variable tracking.
- The generated `gt-ia64.h` included at the end supplies GC metadata for `GTY` globals in this file.

## Risks And Edge Cases

- The chunk begins mid-function at `get_max_pos`; the declaration and earlier checks for `pos_6`/`pos_5` are outside this slice. Any standalone reading of the first lines lacks the full function contract.
- `get_template` assumes the DFA state contains a recognizable template reservation for position 3 or 6; missing or mismatched CPU-unit codes lead to `gcc_unreachable`.
- Bundling relies on generated automaton state layout for debug dumping via a local `DFA_chip` struct. The comments warn that adding automata in the `.md` file requires updating this mirrored structure.
- Bundle reconstruction walks backward while mutating the insn stream. Position accounting is delicate for long insns, asm/unknown insns, group barriers, and nops inserted before versus after an insn.
- The `.mbb`/`.bbb` EH-region note propagation assumes following empty insns are recognized as `CODE_FOR_nop` or `CODE_FOR_nop_b`; unexpected patterns trip checking assertions.
- `final_emit_insn_group_barriers` replays group-barrier analysis when early stop bits are inserted behind a previous cycle mark. Incorrect `stops_p` sizing or stale insn UIDs could corrupt that replay.
- `ia64_reorg` temporarily changes global compilation state (`ia64_final_schedule`, `reload_completed`, `epilogue_completed`, bundle-state globals, `stops_p`) and must restore/free it on all normal paths.
- `ia64_output_mi_thunk` manually performs a minimal compilation/finalization path for thunks. It toggles `reload_completed` and `epilogue_completed`, uses fixed scratch registers, and assumes call splitting plus `emit_all_insn_group_barriers` are sufficient without full scheduling.
- Unwind directive emission uses assertions to enforce exact RTL note shapes. New prologue/epilogue RTL forms must add corresponding CFA processing rather than relying on guessing.
- `process_cfa_offset` silently ignores unsupported general registers after noting they cannot be represented in unwind info; this is intentional but may hide newly important save locations.
- HP-UX, VMS, SysV4, ILP32, PIC, GNU assembler, and GNU linker branches all alter emitted names or assembly. Cross-target behavior is highly flag-sensitive.
- `ia64_init_builtins` does not register non-HP-UX TFmode builtins under HP-UX because `__float128` is a `long double` synonym there; code expecting those builtin decl slots to be populated must account for target differences.
- Vector permutation expansion uses trial emission and recognition. Helpers must remove failed direct `vec_select` attempts and must not leak temporary sequences in testing mode.
- `expand_vec_perm_shrp` excludes `V2SFmode` to avoid forcing it through integer registers and has endian-specific element-numbering constraints.
- `expand_vec_perm_interleave_2` uses bit masks over permutation element indices; the visible supported vector modes keep the mask width small, but adding wider vectors would require checking assumptions around `unsigned contents` and constants like `0x5555`.
- `ia64_vectorize_vec_perm_const` has a retry path when operands are equal but the mask appears two-operand. This keeps the testing hook and emitting hook consistent, but changes here can easily create mismatches between `target == NULL` testing and real expansion.

## Unresolved Cross-Chunk References

- The start of `get_max_pos`, the `bundle_name` table, CPU-unit globals, scheduler globals, and all bundle-state data structures are in the previous chunk.
- The implementations of `issue_nops_and_insn`, `insert_bundle_state`, `try_issue_nops`, and `try_issue_insn` are immediately before this chunk and are needed to fully reason about bundling state generation.
- The definitions of `ia64_safe_itanium_class`, `ia64_safe_type`, group-barrier dependency tracking, speculation support, frame layout construction, and call expansion all live earlier in `ia64.cc`.
- Generated machine-description files define the instruction codes, attributes, and recognizer behavior assumed by this chunk; those files are not visible here.
- The `TARGET_INITIALIZER` macro expansion and hook bindings are outside this slice, so this chunk shows hook implementations but not every preprocessor mapping from hook name to function.
- `gt-ia64.h` is included after `targetm`, but its generated contents are not present in this chunk.
