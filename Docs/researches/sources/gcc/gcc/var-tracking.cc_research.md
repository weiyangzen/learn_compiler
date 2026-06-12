# Research: sources/gcc/gcc/var-tracking.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c53bdc949732_0001: lines 1-9839
- chunk_47f8cc7a596f_0002: lines 9840-10629

## Synthesized Findings

### chunk_c53bdc949732_0001 lines 1-9839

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


### chunk_47f8cc7a596f_0002 lines 9840-10629

# Chunk Research: chunk_47f8cc7a596f_0002

Source: `sources/gcc/gcc/var-tracking.cc`, lines 9840-10629.

## Scope

This chunk covers the end of function-parameter seeding for the variable-tracking pass, then the pass setup/teardown and public pass entry points. The range starts inside `vt_add_function_parameter`, includes CFA base initialization, conversion of debug markers to notes, RTL scanning into variable-tracking micro-operations, deletion of VTA debug insns, final cleanup, `variable_tracking_main`, the RTL pass wrapper class, and `make_pass_variable_tracking`.

## APIs and Entry Points

- Tail of `vt_add_function_parameter(tree parm)` seeds the entry block `out` dataflow set for one parameter once earlier lines have validated `DECL_RTL`, `DECL_INCOMING_RTL`, declaration/offset matching, and trackability.
- `static void vt_add_function_parameters(void)` iterates `DECL_ARGUMENTS(current_function_decl)` and also handles a nameless artificial result value expression that aliases a parameter.
- `static void vt_init_cfa_base(void)` initializes `cfa_base_rtx`/`cfa_base_offset`, records cselib base-value relationships, and preserves a cselib value for CFA rewriting.
- `static rtx_insn *reemit_marker_as_note(rtx_insn *insn)` converts supported `MARKER_DEBUG_INSN` markers into `NOTE_INSN_BEGIN_STMT` or `NOTE_INSN_INLINE_ENTRY` notes when non-bind markers are enabled.
- `static bool vt_initialize(void)` allocates per-block state, initializes global variable-tracking/cselib state, analyzes CFA/stack adjustment setup, seeds function parameters, and walks RTL insns to build each block's micro-operation vector.
- `static inline void delete_vta_debug_insn(rtx_insn *insn)` removes one debug insn or rewrites a named label debug insn into `NOTE_INSN_DELETED_DEBUG_LABEL`.
- `void delete_vta_debug_insns(bool use_cfg)` deletes all debug insns using either CFG block iteration or raw insn-chain iteration.
- `static void vt_debug_insns_local(bool skipped)` is the fallback local pass stub; in this chunk it just deletes VTA debug insns.
- `static void vt_finalize(void)` releases variable-tracking, cselib, pool, vector, bitmap, and per-basic-block state allocated by initialization and analysis.
- `static inline unsigned int variable_tracking_main_1(void)` drives the pass: early exits, initialization, global location solving, retry without assignments if needed, note emission, cleanup, and fallback deletion.
- `unsigned int variable_tracking_main(void)` preserves and restores `flag_var_tracking_assignments` around `variable_tracking_main_1`.
- `pass_variable_tracking` is the RTL pass implementation; its `gate` checks `flag_var_tracking && !targetm.delay_vartrack`, and `execute` calls `variable_tracking_main`.
- `rtl_opt_pass *make_pass_variable_tracking(gcc::context *ctxt)` constructs the pass object.

## Control Flow

The first visible block is the late path of `vt_add_function_parameter`. For debug-bind targets that are not `PARALLEL`, it obtains a lowpart RTL for the incoming location, asks cselib for a value, preserves that value, and records it as the variable part. If the incoming location is memory and cselib can name the address expression, it rewrites the MEM address through the cselib value before continuing. Register parameters are inserted into `out->regs[REGNO]` and the variable table; value-backed parameters additionally get `ENTRY_VALUE` permanent equivalences, special referenced-integral memory entry values, and wider integer-mode register entry values. Multi-register `PARALLEL` parameters are accepted only for multipart variables and only if earlier `vt_get_decl_and_offset` succeeded. Memory parameters are recorded with their lowpart MEM.

`vt_add_function_parameters` is a simple wrapper over visible function arguments, plus one ABI-oriented result case: if `DECL_RESULT` has a value expression that unwraps to an artificial, nameless, non-ignored `PARM_DECL`, that synthetic parameter is seeded too.

`vt_initialize` first allocates `variable_tracking_info` aux data for all blocks, creates the empty shared variable hash and the `changed_variables` table, and initializes every block's `in`, `out`, and `permp` state. When debug-bind insns may exist, it initializes cselib with memory recording and constant preservation, allocates `scratch_regs`, creates `preserved_values`, and creates the global address cache.

The next phase establishes permanent cselib equivalences between the virtual frame/argument pointer, the stack pointer, and the incoming frame SP offset. It preserves the initial virtual CFA register value and, for fixed non-hard-frame registers, marks the value as a CFA base value. If there is a nonzero offset from incoming SP, it preserves the stack-pointer value and records the stack-pointer equivalence before recording the reverse virtual-base equivalence, because cselib's SP-derived-value handling would otherwise hide the expression.

CFA base setup then branches on frame layout:

- With no frame pointer, `vt_stack_adjustments()` must prove stack adjustments are usable; failure returns `false`. If the virtual CFA pointer eliminates to `stack_pointer_rtx`, `vt_init_cfa_base()` is called.
- With a frame pointer and no stack realignment, the code computes `fp_cfa_offset` only if the virtual CFA pointer eliminates to `hard_frame_pointer_rtx`, adjusting for a `PLUS` elimination offset.
- With stack realignment and a DRAP register, it initializes CFA base only when the virtual pointer eliminates to the hard frame pointer. The comment notes this path does not work when `FRAME_POINTER_CFA_OFFSET` is defined.

After parameter seeding, `vt_initialize` walks basic blocks, coalescing runs of fallthrough blocks with single predecessors so cselib state can flow through them before reset. For each insn, it optionally records pre-stack-adjust micro-operations, calls `adjust_insn`, converts debug markers to notes, runs call-argument preparation and `cselib_process_insn`, falls back to `add_with_sets` if the cselib hook did not run, cancels RTL temporary changes, records post-stack-adjust micro-operations, and detects the hard-frame-pointer setter insn to initialize CFA base and disassociate SP from FP. Each block's final stack adjustment is asserted to match the value observed before scanning. At the end of each fallthrough run, cselib preserves only needed values, resets the table, and clears the record-sets hook. Initialization marks the entry block flooded, clears `cfa_base_rtx`, and returns success.

`variable_tracking_main_1` is the top-level policy controller. It deletes debug insns and returns early when var tracking is disabled but debug insns need cleanup, when assignment tracking is explicitly disabled with a negative value, or when the target has no register allocation. It also skips expensive global tracking for very dense CFGs over 500 blocks by calling the local fallback. On normal paths it initializes, calls `vt_find_locations`, retries once with `flag_var_tracking_assignments = 0` if assignment-aware tracking failed, dumps detailed state if requested, emits notes under `TV_VAR_TRACKING_EMIT`, finalizes, and deletes any remaining local debug insns.

## State

- Per-basic-block state is stored in `VTI(bb)`: `visited`, `flooded`, `in`, `out`, `permp`, `mos`, and stack-adjust fields.
- Shared variable-tracking state initialized here includes `empty_shared_hash`, `changed_variables`, allocator pools, `vui_vec`, `vui_allocated`, and block aux storage.
- Debug-bind/cselib-only state includes `scratch_regs`, `preserved_values`, `global_get_addr_cache`, `cselib_record_sets_hook`, `cselib_hook_called`, and permanent cselib equivalences.
- CFA tracking state includes `cfa_base_rtx`, `cfa_base_offset`, `hard_frame_pointer_adjustment`, `fp_cfa_offset`, and frame-layout globals such as `frame_pointer_needed`, `crtl->stack_realign_tried`, and `stack_realign_drap`.
- `debug_label_num` is file-static and intentionally not reset between functions, giving deleted-debug-label notes unique numbers across the compilation.
- `variable_tracking_main` saves and restores the global `flag_var_tracking_assignments`; `variable_tracking_main_1` may temporarily set it to zero for the retry path.
- Under `HAVE_window_save`, `windowed_parm_regs` is accumulated by parameter handling outside/inside this chunk and freed in `vt_finalize`.

## Dependencies

This chunk depends on GCC RTL, CFG, tree, cselib, and pass-manager APIs. Important visible dependencies include:

- RTL predicates/builders/mutators: `REG_P`, `MEM_P`, `GET_CODE`, `PARALLEL`, `XEXP`, `XVECEXP`, `XVECLEN`, `gen_rtx_MEM`, `gen_rtx_REG`, `replace_equiv_address_nv`, `var_lowpart`, `delete_insn`, `emit_note_before`, `PUT_CODE`, and note/debug-insn accessors.
- Tree and declaration APIs: `DECL_ARGUMENTS`, `DECL_CHAIN`, `DECL_RESULT`, `DECL_HAS_VALUE_EXPR_P`, `DECL_VALUE_EXPR`, `INDIRECT_REF_P`, `TREE_OPERAND`, `TREE_CODE`, `TREE_TYPE`, `REFERENCE_TYPE`, `PARM_DECL`, `LABEL_DECL`, `DECL_ARTIFICIAL`, `DECL_IGNORED_P`, `DECL_NAMELESS`, and `SET_DECL_RTL`.
- Variable-tracking helpers defined elsewhere in the file: `set_variable_part`, `attrs_list_insert`, `dv_from_decl`, `dv_from_value`, `dv_is_value_p`, `dv_as_value`, `dv_onepart_p`, `track_loc_p`, `vt_get_decl_and_offset`, `get_tracked_reg_offset`, `vt_stack_adjustments`, `adjust_insn`, `add_with_sets`, `prepare_call_arguments`, `vt_find_locations`, `vt_emit_notes`, `dataflow_set_*`, dump helpers, and pool objects.
- cselib APIs: `cselib_init`, `cselib_lookup_from_insn`, `cselib_lookup`, `cselib_add_permanent_equiv`, `cselib_preserve_cfa_base_value`, `cselib_record_sp_cfa_base_equiv`, `cselib_invalidate_rtx`, `cselib_set_value_sp_based`, `cselib_preserved_value_p`, `cselib_process_insn`, `cselib_preserve_only_values`, `cselib_reset_table`, `cselib_get_next_uid`, and `cselib_finish`.
- Target and frame-layout hooks/macros: `FRAME_POINTER_CFA_OFFSET`, `ARG_POINTER_CFA_OFFSET`, `INCOMING_FRAME_SP_OFFSET`, `FIRST_PSEUDO_REGISTER`, `FIRST_PARM_OFFSET`, `fixed_regs`, `targetm.no_register_allocation`, `targetm.delay_vartrack`, `ira_use_lra_p`, `lra_eliminate_regs`, and `eliminate_regs`.
- Pass-manager types: `pass_data`, `rtl_opt_pass`, `RTL_PASS`, `TV_VAR_TRACKING`, `OPTGROUP_NONE`, and `gcc::context`.

## Risks and Edge Cases

- The chunk begins mid-function, so the correctness of visible parameter insertion depends on earlier validation of `incoming`, `mode`, `const_offset`, `incoming_ok`, and declaration/offset matching. In particular, the `PARALLEL` path explicitly relies on `vt_get_decl_and_offset` having succeeded earlier.
- Debug-bind parameter value tracking silently degrades when cselib returns no value, especially for the noted case of float-typed values in memory.
- `cselib_lookup_from_insn(XEXP(incoming, 0), mode, ...)` uses the parameter value mode while looking up a MEM address expression; this may be intentional in context but is a mode-sensitive cross-component dependency.
- Register parameter handling asserts hard registers only. If pseudos survive this pass despite the top-level target checks and compiler pipeline assumptions, assertions or incorrect tracking would follow.
- The wider integer entry-value loop stops at the first non-`HWI_COMPUTABLE_MODE_P` wider mode. Architectures with unusual integer modes may record fewer entry values than expected.
- `vt_init_cfa_base` can set `cfa_base_rtx` and `cfa_base_offset` before returning early when debug-bind insns are unavailable. Later CFA rewriting paths need to tolerate a CFA base without preserved cselib state.
- `vt_initialize` returns `false` only in the no-frame-pointer stack-adjustment check. Callers then still call `vt_finalize`, so all allocations before that return must be valid for teardown.
- Debug marker conversion deletes the original marker even if `cfun->debug_nonbind_markers` is false and no replacement note is emitted.
- `delete_vta_debug_insn` rewrites a label debug insn in place only if the label has a name and no RTL set. Other debug insns are deleted, which means fallback paths can intentionally discard assignment tracking information.
- Dense-CFG bailout uses integer division `n_edges / n_basic_blocks >= 20` only after checking the block count threshold. This is a heuristic that may skip global tracking for functions whose debug information would otherwise benefit from it.
- The retry path after `vt_find_locations` failure finalizes, deletes debug insns, disables assignment tracking, reinitializes, and asserts that the second initialization succeeds. A second `vt_initialize` failure would be an internal compiler error rather than graceful fallback.
- `vt_finalize` assumes `vt_initialize` got far enough to create `empty_shared_hash` and `changed_variables`. The visible callers follow that pattern, but external changes to initialization error paths would need to preserve it.

## Unresolved Cross-Chunk References

- The requested range starts inside `vt_add_function_parameter`; setup of `decl_rtl`, `incoming`, `mode`, `const_offset`, `incoming_ok`, target-specific window-register rewrites, and `track_loc_p` filtering is before line 9840.
- `vt_get_decl_and_offset`, `record_entry_value`, and the beginning of `vt_add_function_parameter` are immediately before this chunk and are needed to fully explain parameter seeding.
- The definitions of dataflow mutation helpers (`set_variable_part`, `attrs_list_insert`, `dataflow_set_*`) and the representation of `decl_or_value`, `variable`, `attrs`, and `location_chain` are outside this chunk.
- Micro-operation creation beyond explicit `MO_ADJUST` entries depends on `adjust_insn`, `add_with_sets`, `prepare_call_arguments`, and cselib hooks defined earlier.
- Stack/CFA correctness depends on earlier helpers such as `vt_stack_adjustments`, `fp_setter_insn`, `vt_equate_reg_base_value`, and `insn_stack_adjust_offset_pre_post`.
- The global fixed-point analysis and debug-note emission are outside this range in `vt_find_locations` and `vt_emit_notes`.
- `delete_vta_debug_insns` is externally visible within the translation unit/linkage context; any callers outside this visible range can choose CFG or non-CFG deletion mode.
- Pass scheduling around `pass_variable_tracking` is not visible here; the gate only says this pass runs when var tracking is enabled and the target does not delay var tracking.

