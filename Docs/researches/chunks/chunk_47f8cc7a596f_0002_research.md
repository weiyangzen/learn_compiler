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
