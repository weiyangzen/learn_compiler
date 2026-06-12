# Research: sources/gcc/gcc/tree-ssa-loop-manip.h

## Purpose

This header exposes the high-level Tree SSA loop transformation helpers used by GCC passes that need to preserve loop form while editing induction variables, loop exits, and unrolling state. It is the public contract for loop-closed SSA maintenance and for structural loop rewrites that happen above lower-level CFG duplication primitives.

## Important APIs/data structures

- `transform_callback`: callback type used by `tree_transform_and_unroll_loop` to let a caller mutate the main loop before body duplication.
- `insert_iv_increment`: inserts a prepared `gimple_seq` at a canonical IV increment point.
- `create_iv`: builds a new induction variable around a loop header PHI and an increment statement, returning SSA names before/after the step.
- `rewrite_into_loop_closed_ssa` and `verify_loop_closed_ssa`: establish and validate loop-closed SSA, the invariant that loop-defined names are not used outside the loop without an exit PHI.
- `split_loop_exit_edge`: edge split helper that preserves loop-closed SSA by creating forwarding PHIs when needed.
- `ip_end_pos`, `ip_normal_pos`, `standard_iv_increment_position`: placement helpers for loop increment code.
- `gimple_duplicate_loop_body_to_header_edge`: Tree-SSA-aware loop body duplication wrapper over CFG loop duplication.
- `can_unroll_loop_p`, `niter_for_unrolled_loop`, `tree_transform_and_unroll_loop`, `tree_unroll_loop`: unrolling entry points.
- `canonicalize_loop_ivs`: rewrites loop header PHIs to depend on one canonical counter IV.
- `loop_invariant_motion_in_fun`: entry point for loop invariant motion over a function.

The key external data structures are `class loop`, `gimple_stmt_iterator`, `tree`, `edge`, `basic_block`, `sbitmap`, `vec<edge>`, and `class tree_niter_desc`.

## Control flow

The header implies three main workflows.

First, SSA repair: a pass mutates loop code, then calls `rewrite_into_loop_closed_ssa`, optionally followed by `verify_loop_closed_ssa` in checking builds.

Second, IV construction: a pass computes a placement with `standard_iv_increment_position`, creates a loop counter via `create_iv`, and uses the returned SSA names to rewrite other loop expressions.

Third, unrolling: a caller checks `can_unroll_loop_p`, obtains or reuses a `tree_niter_desc`, then invokes `tree_transform_and_unroll_loop` or `tree_unroll_loop` to version, duplicate, and repair the loop.

## Dependencies

This header depends on GCC middle-end loop and Tree SSA infrastructure:

- CFG loop objects and exits through `class loop`, `edge`, and `basic_block`.
- GIMPLE insertion state via `gimple_stmt_iterator` and `gimple_seq`.
- Scalar evolution / iteration analysis via `class tree_niter_desc`.
- SSA update machinery through the loop-closed SSA entry points.

The declarations also assume surrounding globals such as `flag_checking`.

## Integration points

- Used by loop transforms that synthesize or rewrite induction variables.
- Consumes iteration facts produced by `tree-ssa-loop-niter.*` for safe unrolling decisions.
- Wraps lower-level CFG duplication/splitting helpers so callers can stay in Tree SSA form.
- Provides validation hooks that checking builds and debug-oriented passes can call after structural loop rewrites.

## Risks

- The API is stateful: callers must respect loop preheaders, simple latches, SSA update queues, and loop-closed SSA invariants.
- `tree_transform_and_unroll_loop` accepts a callback that can break assumptions if it edits the loop in ways the later duplication/repair steps do not expect.
- Increment placement helpers expose two legal insertion positions; choosing the wrong one can change semantics around exit tests.
- The header does not encode ownership or lifetime constraints, so misuse is easy if the caller has stale `loop`, `edge`, or `gimple_stmt_iterator` references after CFG edits.

## Test/build signals

- `checking_verify_loop_closed_ssa` shows the intended debug-time validation path under `flag_checking`.
- The API shape strongly signals that callers are expected to run SSA repair after transformations rather than editing raw CFG and hoping later passes fix it.
- Presence of both `verify_*` and transformation entry points suggests this header sits on hot, correctness-sensitive paths rather than test-only utilities.
