# Research: sources/gcc/gcc/combine-stack-adj.cc

## Purpose

`combine-stack-adj.cc` implements a GCC RTL optimization pass that reduces redundant stack-pointer adjustments inside each basic block. It tracks constant stack adjustments, records intervening stack-based references, and attempts to fold multiple `sp += const` style updates into a single surviving instruction. The file is explicitly aimed at targets where outgoing arguments are not pre-accumulated and where stack alignment or push limitations make separate adjust/store pairs expensive.

## Important APIs and Data Structures

`struct csa_reflist` is the core transient data structure. Each node records:

- `sp_offset`: the stack-relative offset observed when the reference was recorded.
- `insn`: the RTL instruction containing the reference.
- `ref`: a pointer to the mutable RTL subexpression that must be rewritten if the stack adjustment moves.
- `next`: the singly-linked continuation.

Key helpers are narrowly scoped around stack-pattern recognition and safe RTL rewriting:

- `stack_memref_p(rtx)`: accepts only `MEM` expressions of the form `(sp)` or `(sp + const)`.
- `single_set_for_csa(rtx_insn *)`: wraps `single_set` but also accepts a restricted `PARALLEL` form used for targets that tie frame-pointer and stack-pointer adjustments together.
- `record_one_stack_ref(...)` and `record_stack_refs(...)`: capture stack references that must be retargeted if an earlier/later adjustment is merged away.
- `no_unhandled_cfa(rtx_insn *)`: rejects frame-related instructions carrying CFA note kinds that this pass does not know how to preserve.
- `try_apply_stack_adjustment(...)`: stages all RTL mutations with `validate_change`, updates stack references, and commits them with `apply_change_group()`.
- `maybe_move_args_size_note(...)`, `force_move_args_size_note(...)`, and `maybe_merge_cfa_adjust(...)`: preserve unwinding and call-argument metadata when an adjustment instruction is deleted or merged.

The pass relies heavily on GCC RTL and dataflow APIs, especially `validate_change`, `apply_change_group`, `replace_equiv_address[_nv]`, `plus_constant`, `df_simulate_one_insn_forwards`, `DF_LR_IN`, and bitmap liveness helpers.

## Control Flow

The entry point is `combine_stack_adjustments()`, which allocates a reusable liveness bitmap and runs `combine_stack_adjustments_for_block()` on every basic block in `cfun`.

`combine_stack_adjustments_for_block()` is the main algorithm:

1. Initialize forward dataflow state from `DF_LR_IN(bb)`.
2. Walk instructions in block order, skipping non-insns.
3. Detect stack adjustments through `single_set_for_csa()` by recognizing:
   - direct `sp = sp + const`, or
   - postreload forms where `sp` is loaded from another register but a `REG_EQUAL` note still encodes `sp + const`.
4. If this is the first pending adjustment, record it as `last_sp_set` and keep scanning.
5. If another adjustment appears, try to merge:
   - allocations into the first adjustment when CFA handling and all recorded stack references can be safely rewritten;
   - deallocations into the second adjustment, but not when that would effectively combine an allocation followed by a deallocation in a way that could expose accesses outside the allocated area.
6. Separately, recognize push-like stores using `PRE_DEC`, `PRE_INC`, or `PRE_MODIFY` that can absorb the prior adjustment and become plain stores.
7. For ordinary non-call instructions between candidate adjustments, collect stack references with `record_stack_refs()`. For normal insns, only simple stack-addressed memories are accepted; for debug insns, all stack-pointer occurrences are tracked to avoid compare-debug divergence.
8. On calls or any unprocessable stack-pointer use, stop propagation, optionally delete now-neutral `sp += 0` instructions, and clear accumulated state.
9. At end of block, perform the same zero-adjustment cleanup and free temporary structures.

`rest_of_handle_stack_adjustments()` prepares dataflow with `df_note_add_problem()` and `df_analyze()`, then runs the pass. The `pass_stack_adjustments` wrapper exposes this as an RTL pass named `csa`, with `TODO_df_finish` as its finish action.

## Dependencies

The file depends on GCC backend RTL infrastructure rather than frontend IR:

- RTL object/model headers: `rtl.h`, `emit-rtl.h`, `recog.h`, `rtl-iter.h`
- dataflow and CFG support: `df.h`, `cfgrtl.h`
- pass framework: `tree-pass.h`
- target/backend configuration: `backend.h`, `insn-config.h`, `memmodel.h`, `config.h`
- generic support types/utilities: `system.h`, `coretypes.h`

Semantically, it depends on target macros and globals such as `STACK_GROWS_DOWNWARD`, `ACCUMULATE_OUTGOING_ARGS`, `PUSH_ROUNDING`, `stack_pointer_rtx`, and `STACK_POINTER_REGNUM`. Its profitability and even enablement are therefore target-sensitive.

## Integration Points

This pass integrates with several surrounding GCC subsystems:

- RTL pass pipeline: `make_pass_stack_adjustments()` constructs the pass object for scheduler/pipeline registration.
- Dataflow engine: liveness snapshots are required when rewriting postreload stack adjustments that temporarily route through hard registers; the code refuses transformations when clobbers would hit currently live hard registers.
- Exception/unwind metadata: `REG_ARGS_SIZE` and `REG_CFA_ADJUST_CFA` notes are migrated or merged so deleting stack-adjustment insns does not silently lose call-frame information.
- Debug info stability: debug insns are handled more aggressively than normal insns so stack-pointer rewrites do not create `-fcompare-debug` mismatches.
- RTL validation/recognition: every rewrite is speculative until `apply_change_group()` confirms the transformed instructions remain valid for the target.

## Risks

The file is conservative because incorrect movement of stack adjustments can break correctness in target-specific ways:

- It intentionally refuses complex stack-pointer uses. Normal instructions that mention `sp` outside simple stack `MEM` addresses stop propagation.
- It will not combine an allocation followed by a deallocation into the earlier instruction, because that could transiently move accesses outside the actually allocated frame area.
- CFA handling is partial by design. Any frame-related notes other than `REG_CFA_ADJUST_CFA` block deletion/merging.
- Push elimination is intentionally restricted; the pass treats pushes as potentially preferable target instructions and only handles a narrow add-followed-by-push style case.
- Postreload rewrites that copy another insn’s pattern are guarded by hard-register liveness checks, but remain sensitive to target-specific parallel/clobber structure.
- `force_move_args_size_note()` contains an explicit fallback that emits a dummy clobber if no legal host for the note is found, indicating a known awkward corner in unwind/note preservation.

## Test/Build Signals

Signals visible from this file suggest the following validation points:

- Build-time enablement is gated by `flag_combine_stack_adjustments`, and additionally disabled when `ACCUMULATE_OUTGOING_ARGS` is active on targets without `PUSH_ROUNDING`.
- Successful transformations must survive `validate_change()` plus `apply_change_group()`, so target recognition failures naturally suppress unsafe rewrites rather than ICEing immediately.
- The pass requires valid RTL dataflow setup through `df_note_add_problem()` and `df_analyze()`, and it advertises `TODO_df_finish` to close out that state afterward.
- Debug-sensitivity is explicitly called out through special handling of `DEBUG_INSN_P`, so compare-debug style testing is a relevant signal for regressions.
- Unwind and call-frame correctness are guarded through `REG_ARGS_SIZE` and CFA-note preservation logic, making exception handling/unwinding tests relevant for any behavioral verification of this pass.
