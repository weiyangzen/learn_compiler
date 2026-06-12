# Research: sources/gcc/gcc/analyzer/region-model.h

## Purpose
`region-model.h` declares the analyzer's central abstract memory-state model. It defines how symbolic values, memory regions, constraints, dynamic extents, exception state, and state-machine hooks are represented and updated as the exploded graph simulates GIMPLE statements and calls.

## Important APIs and data structures
- `one_way_id_map<T>` is a compact remapping helper used when IDs for symbolic entities are renumbered or canonicalized.
- `region_to_value_map` wraps a `hash_map<const region *, const svalue *>` and is reused both for bindings-like maps and for `region_model::dynamic_extents_t`.
- `purge_stats` records how much analyzer state was discarded during pruning.
- `visitor` is the common traversal hook for `svalue` and `region` subclasses, including `setjmp_svalue`.
- `exception_node` packages thrown/caught exception state as three `svalue *` handles and supports dumping, JSON export, and reachability discovery.
- `region_model` is the core API. Major groups are statement/call updates (`on_stmt_pre`, `on_assignment`, `on_call_pre`, `on_call_post`, `on_return`, `on_setjmp`, `on_longjmp`), memory access (`get_lvalue`, `get_rvalue`, `deref_rvalue`, `set_value`, `read_bytes`, `write_bytes`, `copy_bytes`), control constraints (`eval_condition`, `add_constraint`), stack management (`push_frame`, `pop_frame`), and diagnostics-oriented checks (`check_region_for_write`, `check_region_bounds`, `check_call_args`, `check_for_poison`).
- `region_model_context` is the callback surface between the model and the rest of the analyzer. It carries diagnostic sinks, uncertainty tracking, state-machine lookup, bifurcation, leak notifications, and infinite-loop hooks.
- `noop_region_model_context`, `tentative_region_model_context`, `region_model_context_decorator`, and `annotating_context` provide standard context adapters.
- `model_merger` packages the data needed to reconcile two `region_model` instances at a CFG join, including cross-state widening reuse and changed-meaning tracking.
- `rejected_constraint` and its subclasses preserve failed constraint-add attempts for debugging and diagnostics.
- `engine` bundles a `region_model_manager` with the optional `supergraph`.

## Control flow
The header sketches a layered control flow. Front-end driver code calls `region_model` update methods while traversing statements. Those updates mutate store bindings, constraints, dynamic extent tables, frame state, and exception stacks. Whenever an update has analyzer-visible side effects, the model reports them through `region_model_context`: warnings, notes, events, state-machine transitions, liveness changes, or path splits. Join points use `can_merge_with_p` and `model_merger` to determine whether divergent symbolic states can be reconciled. Special cases such as `setjmp`/`longjmp`, malloc/fd/taint integration, and attribute-based call checking are exposed as dedicated entry points rather than generic hooks.

## Dependencies
- GCC IR and utility types such as `tree`, `gimple`, `gcall`, `gassign`, `greturn`, `gphi`, `pretty_printer`, and `json`.
- Analyzer subsystems: `svalue`, `region`, `known-function-manager`, `region-model-manager`, `pending-diagnostic`, `diagnostic-manager`, `store`, `constraint_manager`, `program_state`, `exploded_graph`, and state machines via `sm_state_map`/`sm_context`.
- Text dump infrastructure from `text-art`.

## Integration points
- `on_setjmp` and `on_longjmp` are implemented with `setjmp-longjmp.cc`.
- `mark_as_valid_fd` is implemented in `sm-fd.cc`.
- `on_realloc_with_move` and `transition_ptr_sval_non_null` are delegated to malloc modeling.
- `mark_as_tainted` is delegated to taint modeling.
- Bounds checks are partially delegated through `check_symbolic_bounds`.
- Factory declarations at the end connect the model to diagnostic producers such as shift-count diagnostics.

## Risks
- The interface surface is very large; invariants are distributed across the model, manager, store, and context layers rather than locally enforced.
- Many operations depend on optional `region_model_context` services, so null or degraded contexts can silently reduce precision or suppress cross-subsystem effects.
- Merge behavior is delicate: unmergeable values, widening reuse, and failed constraints directly affect path explosion versus precision.
- Dynamic extents live outside the region tree, so allocation resizing and purging must stay synchronized with region reachability.

## Test/build signals
- The file is gated by analyzer-only dependencies and is compiled as part of the analyzer build.
- It exposes dedicated selftest support under `CHECKING_P`, including `test_region_model_context` and assertion helpers, which is a strong signal that this header is part of GCC's internal analyzer test scaffolding.
- Multiple dump/JSON entry points indicate heavy use in debugging and regression investigation even when no runtime tests are embedded here.
