# Research: sources/gcc/gcc/cp/coroutines.h

## Purpose

`sources/gcc/gcc/cp/coroutines.h` is the private front-end header that defines the persistent analysis state used by GCC's C++ coroutine lowering pipeline in `coroutines.cc`. It does not implement lowering logic itself; instead it declares the compact data models that the transform pass fills while rewriting a user-authored coroutine into a ramp function, actor/resumer, destroyer, and a synthesized coroutine frame.

## Important APIs/Data Structures

### `param_info`

`param_info` caches per-parameter lowering decisions:

- `field_id` names the corresponding field in the coroutine frame.
- `copy_var` is the local proxy variable that replaces original `PARM_DECL` uses after rewriting.
- `body_uses` is a worklist for parameter uses discovered in the original body.
- `frame_type` and `orig_type` distinguish the stored representation from the original type.
- `fr_copy_dtor` stores cleanup code for exceptional teardown of frame-resident parameter copies.
- Boolean flags classify ABI/lifetime-sensitive cases such as by-reference parameters, rvalue references, `this`, and lambda closure objects.

This struct is central to preserving source-level parameter semantics after the original activation record is replaced by a heap- or elision-backed coroutine frame.

### `suspend_point_info`

Tracks the frame storage associated with each `CO_AWAIT_EXPR`:

- `awaitable_type` is the promoted awaiter type.
- `await_field_id` is the field name used for the awaiter inside the frame.

`coroutines.cc` populates a hash map of these records while scanning and later expanding suspend points.

### `susp_frame_data`

Carries mutable state during statement/expression analysis for await discovery and expansion:

- Function-wide state includes `fs_label`, `suspend_points`, `block_stack`, `bind_stack`, and monotonically increasing `await_number` / `cond_number`.
- Per-statement scratch fields record whether awaiters were seen, whether temporary capture/promotion is required, whether short-circuit truth expressions must be expanded, and whether awaiter initialization exists.

The constructor eagerly allocates tree vectors for bind/block tracking, so walkers can rewrite nested control flow while retaining scope information.

### `local_var_info`

Represents one local that may need promotion into the coroutine frame:

- `field_id` and `field_idx` identify the frame slot.
- `frame_type` records the stored type.
- Flags distinguish lambda capture proxies, statics, and variables with `DECL_VALUE_EXPR`.
- `def_loc` preserves source location for diagnostics.

### `local_vars_frame_data`

Per-walk accumulator used while discovering locals that cross suspension:

- `field_list` is the synthesized frame field list under construction.
- `local_var_uses` records discovered locals.
- `nest_depth` and `bind_indx` produce unique synthesized field names for nested scopes.
- `loc`, `saw_capture`, and `local_var_seen` support diagnostics and bookkeeping.

### `cp_coroutine_transform`

This is the orchestrator class for lowering one coroutine function. Public surface:

- `cp_coroutine_transform(tree, bool)` initializes transform state from an original `FUNCTION_DECL`.
- `cp_valid_coroutine()` reports whether early semantic validation succeeded.
- `apply_transforms()` performs body analysis, frame-shape discovery, and ramp synthesis.
- `finish_transforms()` emits the actor and destroyer bodies after analysis is complete.
- `get_resumer()` / `get_destroyer()` expose synthesized helper decls.

Important private state includes:

- Original and synthesized declarations: `orig_fn_decl`, `resumer`, `destroyer`.
- Frame types: `frame_type`, `frame_ptr_type`, helper function pointer types.
- Cached lowering metadata: `param_uses`, `suspend_points`, `local_var_uses`, `param_dtor_list`, `frame_size`, `await_count`.
- Rewritten AST roots: `coroutine_body`, `body_blocks`.
- Synthesized special nodes: `resume_idx_var`, `fs_label`, `initial_await`, `final_await`.

## Control Flow

The header encodes a two-phase transform design:

1. Construct `cp_coroutine_transform` with the original function and inlining mode.
2. `apply_transforms()` performs semantic/body analysis and computes the final frame layout.
3. `finish_transforms()` emits executable outlined functions using the cached analysis results.

Within that pipeline:

- Parameter analysis fills `param_uses`.
- Await analysis fills `suspend_points` and increments `await_count`.
- Local-variable analysis fills `local_var_uses` and appends frame fields.
- Final code generation consumes all three maps plus synthetic labels/temporaries.

The data structures are therefore intentionally stateful and mutating rather than immutable descriptors.

## Dependencies

This header depends on GCC front-end tree infrastructure rather than standard C++ runtime abstractions:

- `tree` and `location_t` from GCC AST/core type systems.
- `hash_map`, `hash_set`, and `vec` containers from GCC utility headers.
- Coroutine lowering code in `coroutines.cc`, which owns all behavior for these declarations.

No standalone implementation exists here; every field is meaningful only in the context of GCC C++ front-end tree rewriting.

## Integration Points

- `coroutines.cc` is the primary consumer and implementation unit.
- The public `cp_coroutine_transform` methods integrate with the C++ front-end phase that detects `DECL_COROUTINE_P` functions and lowers them after template instantiation.
- Generated actor/destroyer declarations become part of GCC's normal function pipeline after lowering.
- Hash maps keyed by `tree` nodes tie this state directly to GCC's AST identity model.

## Risks

- The structs carry many implicit invariants that are not enforced by types, especially around when `field_id`, `copy_var`, `fr_copy_dtor`, or frame access trees are valid.
- `tree`-identity keyed maps assume node stability and correct traversal ordering; misuse can silently misassociate state.
- Phase ordering is critical: `finish_transforms()` assumes `apply_transforms()` has already filled frame layout and suspend metadata.
- Scope- and lifetime-sensitive flags like `rv_ref`, `this_ptr`, `lambda_cobj`, and `has_value_expr_p` encode subtle semantic distinctions; incorrect population would change generated coroutine behavior.

## Test/Build Signals

Useful signals implied by this header:

- Successful compilation requires the corresponding implementation in `coroutines.cc` to satisfy all declared methods and data uses.
- Regressions will usually surface as GCC front-end bootstrap failures, tree verification failures, or coroutine-specific tests failing in the C++ testsuite.
- Because the header mostly defines state carriers, the strongest validation comes from end-to-end coroutine lowering tests covering parameter passing, local lifetime extension, lambdas, exception paths, and final suspend behavior.
