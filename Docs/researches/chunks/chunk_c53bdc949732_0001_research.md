# Chunk Research: chunk_c53bdc949732_0001

Source path: `sources/gcc/gcc/var-tracking.cc`
Line range: 1-9839

## Scope And Purpose

This chunk contains almost all of GCC's RTL variable tracking implementation up through the middle of function-parameter seeding. The file-level pass computes where source variables and debug values live across RTL instructions, performs forward dataflow over basic blocks, and emits `NOTE_INSN_VAR_LOCATION` notes that later debug-info generation consumes. The chunk starts with the pass overview and includes core data structures, stack-adjustment analysis, RTL address normalization, variable/value location mutation, dataflow convergence, micro-operation construction, note emission, and the beginning of entry parameter handling.

The line range ends inside `vt_add_function_parameter`; later code in the same file is required to finish parameter setup, pass initialization/finalization, and pass registration.

## Main APIs And Types

- `enum micro_operation_type` defines the internal event stream consumed by dataflow and note emission: ordinary uses/sets/copies/clobbers, value uses/sets/locations, calls, and stack adjustments.
- `struct micro_operation` stores an operation type, the associated RTL instruction, and either an RTL location or a stack adjustment.
- `decl_or_value` is a `pointer_mux<tree_node, rtx_def>` used as the common key for source declarations, `DEBUG_EXPR`s, and `VALUE` RTLs. Helpers such as `dv_is_decl_p`, `dv_is_value_p`, `dv_as_decl`, `dv_as_value`, `dv_from_decl`, `dv_from_value`, and `dv_from_rtx` enforce this split.
- `struct attrs` tracks per-hard-register variable/value attributes as `(loc, decl_or_value, offset)` chains.
- `struct location_chain` tracks candidate locations for one variable part and records `set_src` plus initialization status.
- `struct variable_part` and `struct variable` represent a source variable/value as one or more offset-indexed parts. Multi-part variables use up to `MAX_VAR_PARTS` pieces; one-part debug-bind entities use `onepart_aux`.
- `enum onepart_enum` distinguishes normal multi-part variables from one-part user decls, debug expr decls, and CSELIB values.
- `struct loc_exp_dep`, `struct onepart_aux`, and `expand_loc_callback_data` support dependency tracking and recursion control while expanding VALUE/DEBUG_EXPR locations for note emission.
- `struct shared_hash` wraps a refcounted `variable_table_type` to share IN/OUT sets cheaply until mutation.
- `struct dataflow_set` is the core dataflow state: `stack_adjust`, per-register `attrs`, `vars`, and a temporary `traversed_vars` marker for safe traversal during mutation.
- `struct variable_tracking_info` is stored in `BB->aux` and holds the micro-op vector plus IN/OUT/permanent dataflow sets and visitation flags.

## Control Flow

The high-level algorithm in this chunk is:

1. Stack adjustment setup:
   `stack_adjust_offset_pre_post`, `insn_stack_adjust_offset_pre_post`, and `vt_stack_adjustments` compute per-basic-block stack pointer offsets, rejecting inconsistent non-exit incoming offsets. This lets later memory-address processing normalize stack-relative references.

2. RTL memory and address normalization:
   `adjust_mems`, `adjust_mem_uses`, `adjust_mem_stores`, and `adjust_insn` rewrite stack/frame-pointer references into CFA-relative forms, split auto-increment side effects into explicit sets, normalize inline asm operand sharing, and prefer constant values for read-only MEM loads when safe.

3. Variable/value table mutation:
   `var_reg_*`, `var_mem_*`, `set_variable_part`, `delete_variable_part`, `clobber_variable_part`, and related slot helpers update the dataflow set when registers or memory locations become uses, definitions, copies, or clobbers. These routines maintain both the per-register `attrs` lists and the variable hash table.

4. VALUE canonicalization and alias handling:
   `vt_canonicalize_addr`, `clobber_overlapping_mems`, `val_bind`, `val_store`, `val_reset`, and `val_resolve` connect CSELIB VALUEs to physical locations and remove stale MEM bindings when stores may overlap. The one-part canonicalization functions (`canonicalize_values_mark`, `canonicalize_values_star`, `canonicalize_vars_star`, `dataflow_set_equiv_regs`) reshape VALUE equivalence classes into stable canonical star-like forms.

5. Dataflow merge and convergence:
   `dataflow_set_union` is used when debug-bind tracking is unavailable. With debug-bind tracking, `dataflow_set_merge` intersects one-part values/variables and unions multi-part variables, then `dataflow_post_merge_adjust` creates permanent incoming VALUEs where needed. `vt_find_locations` drives the worklist over reverse-postorder/SCC extents and repeatedly calls `compute_bb_dataflow` until OUT sets stop changing or `param_max_vartrack_size` is exceeded.

6. Micro-operation construction:
   `use_type`, `add_uses`, `add_stores`, `reverse_op`, `prepare_call_arguments`, and `add_with_sets` scan RTL instructions using CSELIB information. They classify uses and stores, preserve required VALUEs, record call-argument locations, generate reverse expressions such as `val - const`, and order micro-ops so later simulation sees uses before clobbers/sets and call effects in the intended position.

7. Basic-block simulation:
   `compute_bb_dataflow` starts from a block IN set, replays every micro-op, and updates the OUT set. Its switch handles call clobbers, ordinary variable uses, debug `VAR_LOCATION`s, VALUE uses/sets, copies, stores, clobbers, and stack adjustments. After replay, it canonicalizes value equivalences and compares the previous OUT set with the new one.

8. Note emission:
   `vt_emit_notes` walks blocks in layout order, first emitting differences between the current rolling set and each block IN set, then replaying block micro-ops through `emit_notes_in_bb`. Changed variables are tracked in `changed_variables`, value/debug-expression dependencies are back-propagated through `process_changed_values`, and `emit_note_insn_var_location` builds `VAR_LOCATION` RTL notes before/after the relevant instruction or during a call.

9. Function parameter seeding:
   `vt_get_decl_and_offset`, `record_entry_value`, and the start of `vt_add_function_parameter` identify incoming parameter locations, rewrite stack-argument addresses through `arg_pointer_rtx` when needed, account for register-window targets, and begin inserting parameter locations into the entry block's OUT set.

## State And Invariants

- `changed_variables` is a temporary hash of variables requiring note emission. A variable's `in_changed_variables` flag and refcount are kept in sync with entries in this table.
- `emit_notes` changes mutation semantics: when false, empty variables are dropped from dataflow sets; when true, changes are retained long enough to emit disappearance notes.
- `dropped_values` preserves auxiliary state for one-part VALUE/DEBUG_EXPR entries whose live location lists became empty but whose dependency information may still be needed during note emission.
- `empty_shared_hash` is the canonical empty variable hash used by newly initialized or cleared sets.
- `global_get_addr_cache` and `local_get_addr_cache` cache canonical VALUE-based addresses. The local cache is per basic block or per emission walk and must be discarded after use.
- `preserved_values` records CSELIB VALUE RTLs preserved for later note expansion.
- `call_arguments` is built before call micro-op insertion and attached to `MO_CALL`.
- `cfa_base_rtx`, `cfa_base_offset`, and `hard_frame_pointer_adjustment` drive CFA-relative address rewriting.
- `windowed_parm_regs` exists only for targets with `HAVE_window_save` and records incoming/outgoing parameter register mappings.
- One-part location chains are expected to be in `loc_cmp` order after canonicalization. Debug-checking traversals enforce this.
- Multi-part variables are sorted by byte offset, limited to `MAX_VAR_PARTS`, and only constant offsets in `[0, MAX_VAR_PARTS - 1]` are tracked.
- `VALUE_RECURSED_INTO`, `NO_LOC_P`, `VALUE_CHANGED`, and `DECL_CHANGED` reuse RTL/tree flags to track recursive expansion state and whether current locations need recomputation.

## Dependencies

This chunk depends heavily on GCC RTL, tree, CFG, dataflow, and target hooks:

- RTL/tree APIs: `rtx`, `rtx_insn`, `tree`, `REG_EXPR`, `REG_OFFSET`, `MEM_EXPR`, `MEM_OFFSET`, `VAR_LOCATION`, `DEBUG_EXPR`, `VALUE`, `ENTRY_VALUE`, `gen_rtx_*`, `simplify_*`, `note_uses`, `note_stores`, `emit_note_before/after`, and register/memory mode helpers.
- CFG APIs: `basic_block`, `edge`, `FOR_EACH_BB_FN`, `ENTRY_BLOCK_PTR_FOR_FN`, `EXIT_BLOCK_PTR_FOR_FN`, reverse postorder/SCC utilities, and `BB_HEAD/BB_END`.
- CSELIB APIs: `cselib_lookup`, `cselib_preserve_value`, `cselib_expand_value_rtx_cb`, `cselib_add_permanent_equiv`, `cselib_record_sets_hook` callback protocol, preserved value checks, and canonical CSELIB values.
- Target hooks and ABI helpers: `targetm.delegitimize_address`, `targetm.calls.function_arg`, `function_arg_advance`, `apply_pass_by_reference_rules`, `insn_callee_abi`, register-window macros, and frame/CFA globals.
- GCC utility containers/allocators: `hash_table`, `hash_map`, `vec`, `auto_vec`, `bitmap`, `sbitmap`, `fibonacci_heap`, pool/object allocators, and `pointer_mux`.
- Diagnostics/dumps/statistics: `dump_file`, `dump_flags`, `inform`, `statistics_counter_event`, `timevar_push/pop`.

## Risks And Edge Cases

- Refcounted sharing is subtle. `shared_hash` and shared `variable` objects must be unshared before mutation; missed unsharing can corrupt predecessor/successor dataflow sets, while unnecessary unsharing can increase memory pressure.
- One-part VALUE canonicalization is fragile. It relies on ordered location chains, temporary RTL flags, and bidirectional equivalence links. A broken canonicalization can cause non-convergence, missed debug locations, or recursive expansion cycles.
- Memory overlap handling depends on canonicalized VALUE-based addresses and `canon_true_dependence`. Incorrect address canonicalization can either drop valid MEM locations or keep stale aliased ones.
- Call handling has two separate concerns: ABI clobbers and call-argument debug locations. `dataflow_set_clear_at_call` must not preserve call-varying memory incorrectly, and `prepare_call_arguments` must match target calling convention details.
- Stack/CFA rewriting is target-sensitive. Unsupported stack restore patterns can make stack adjustments inconsistent; the chunk deliberately tolerates exit-block mismatches for shrink-wrapped functions but rejects other mismatches.
- Debug-bind mode and non-debug-bind mode use different merge semantics: one-part values are intersected in debug-bind mode, while older tracking uses unions. This makes behavior sensitive to `MAY_HAVE_DEBUG_BIND_INSNS`.
- Initialization tracking is optional via `flag_var_tracking_uninit`. The code often upgrades statuses when the flag is off; changes here can affect uninitialized-variable debug annotations.
- Parameter handling at the chunk boundary is incomplete in this report. The visible code already handles DRAP/internal argument pointer rewriting and register-window mappings, but the actual insertion of debug-bind parameter VALUEs continues beyond line 9839.
- Size guard `param_max_vartrack_size` can abort full tracking and trigger fallback behavior outside this chunk. Large functions with many value equivalences are at risk.
- Several comments flag known limitations, including multi-location one-part values, invisible-reference parameters, and MEM discovery through VALUE chains.

## Unresolved Cross-Chunk References

- `vt_add_function_parameter` is cut off at line 9839. The remaining parameter insertion logic, `vt_add_function_parameters`, and how entry values are finally recorded are in the next chunk.
- `vt_initialize`, `vt_finalize`, and pass registration are declared in this chunk but implemented after the requested range. They allocate global state, wire CSELIB hooks, scan instructions into micro-ops, retry without assignment tracking if needed, and register the RTL pass.
- The end-to-end caller sequence for `vt_stack_adjustments`, `adjust_insn`, `vt_find_locations`, and `vt_emit_notes` is not fully visible in this chunk; it is expected in initialization/execution code after line 9839.
- Cleanup of `preserved_values`, `global_get_addr_cache`, `scratch_regs`, pools, and per-BB `variable_tracking_info` objects is only partially inferable here and must be confirmed in the later finalization code.
- Any fallback path when variable tracking size limits are exceeded is signaled in `vt_find_locations` but resolved by code beyond this line range.
