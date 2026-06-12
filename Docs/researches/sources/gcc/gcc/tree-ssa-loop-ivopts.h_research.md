# Research: sources/gcc/gcc/tree-ssa-loop-ivopts.h

## Purpose

This header is the narrow public surface for GCC's GIMPLE-level induction variable optimization pass ("ivopts"). It exposes the main pass entry point, selected helper predicates used by other loop/SSA code, debugging dump hooks, and a utility for creating a canonical induction variable. The file itself contains no implementation logic; its role is to make the pass and a few supporting routines callable without exposing the large internal state model that lives in `tree-ssa-loop-ivopts.cc`.

## Important APIs/data structures

- `void tree_ssa_iv_optimize (void);`
  - Main pass entry point. The implementation in `tree-ssa-loop-ivopts.cc` initializes per-pass state, walks loops from innermost to outermost, optimizes each loop, releases eliminated SSA defs, and resets scalar-evolution / iteration caches afterward.
- `void create_canonical_iv (class loop *, edge, tree, tree * = NULL, tree * = NULL);`
  - Declares a loop utility for building a canonical IV on a chosen edge. It is declared here but not implemented in the listed `.cc` file, which makes this header an integration point between ivopts clients and some other compilation unit.
- Debug dump hooks:
  - `dump_iv (FILE *, struct iv *)`
  - `dump_use (FILE *, struct iv_use *)`
  - `dump_uses (FILE *, struct ivopts_data *)`
  - `dump_cand (FILE *, struct iv_cand *)`
  - These are declaration-only in the header. In the implementation file, the concrete dump functions expose internal `iv`, `iv_use`, `iv_group`, and `iv_cand` state to `dump_file` diagnostics.
- Invariance / safety helpers:
  - `contains_abnormal_ssa_name_p (tree)`
  - `outermost_invariant_loop_for_expr (class loop *, tree)`
  - `expr_invariant_in_loop_p (class loop *, tree)`
  - `may_be_nonaddressable_p (tree expr)`
  - These routines provide reusable predicates around SSA safety, loop invariance, and addressability. Their implementations in the `.cc` file are recursive tree walkers over GCC IR nodes.

Notably absent from the header are the core internal data structures (`iv`, `iv_use`, `iv_group`, `iv_cand`, `ivopts_data`, `iv_ca`) and most transformation logic. The interface deliberately hides the pass internals and exposes only forward-declared struct usage where needed for diagnostics.

## Control flow

The header has no executable control flow. Its functional control-flow impact is indirect:

- External code can call `tree_ssa_iv_optimize` to run the optimization pass.
- External code can query invariance or abnormal-SSA properties through the helper predicates.
- External code can request textual dumps of IV state if it already has access to the internal objects.
- External code can request canonical-IV creation via `create_canonical_iv`.

Within the implementation file, the declared APIs map onto distinct control-flow roles:

- `tree_ssa_iv_optimize` is the top-level driver.
- `outermost_invariant_loop_for_expr` and `expr_invariant_in_loop_p` recursively inspect expression operands and SSA defining blocks.
- `contains_abnormal_ssa_name_p` walks an expression tree and aborts on abnormal-PHI-backed SSA names.
- `may_be_nonaddressable_p` recursively classifies tree forms that cannot safely participate in address construction.

## Dependencies

- Depends on GCC core IR types being available before inclusion:
  - `tree`
  - `FILE`
  - `class loop`
  - `edge`
  - forward-declared internal structs such as `iv`, `iv_use`, `ivopts_data`, `iv_cand`
- The actual semantics rely on the implementation file's inclusion stack, which pulls in GIMPLE, CFG, loop, scalar-evolution, alias, RTL-cost, and target-hook support.
- The header guard `GCC_TREE_SSA_LOOP_IVOPTS_H` keeps the declarations single-defined across the compiler.

## Integration points

- Pass manager / loop optimization pipeline:
  - `tree_ssa_iv_optimize` is the externally visible hook that runs the IV optimization pass over the current function's loop forest.
- Other loop/SSA analyses:
  - `outermost_invariant_loop_for_expr` and `expr_invariant_in_loop_p` can be reused by code needing a cheap "obviously invariant" test relative to a loop.
- Safety checks around iteration analysis:
  - `contains_abnormal_ssa_name_p` is used inside the implementation to reject unsafe iteration-count expressions, and the declaration allows reuse elsewhere.
- Address formation code:
  - `may_be_nonaddressable_p` is available to code that needs to decide whether a tree can safely become an address operand.
- Debugging / diagnostics:
  - The dump functions are integration points for debug output in GCC dump streams.
- Canonical loop-IV creation:
  - `create_canonical_iv` is declared here specifically so callers outside this file can request a standard IV form without duplicating logic.

## Risks

- The header exports opaque pointers to internal structs without defining layout. That keeps coupling low, but it means callers must already share the implementation's internal type knowledge to use the dump APIs correctly.
- `create_canonical_iv` is only declared here, not defined in the listed implementation file. Anyone studying only this file pair could incorrectly assume the utility is local to ivopts.
- The exposed helper predicates have "obviously invariant" / syntactic semantics, not a full semantic proof. Callers that treat them as complete dependence analysis could make incorrect transformations.
- The naming `dump_uses` in the header does not match the visible implementation name `dump_groups` in the listed `.cc` excerpt, which is a maintenance signal worth double-checking when navigating call sites.

## Test/build signals

- Build signal:
  - The header is small and declaration-only, so breakage would most likely surface as compile-time signature mismatches, missing definitions, or incomplete-type misuse in callers.
- Link signal:
  - `create_canonical_iv` especially depends on some out-of-file definition being linked in; if that provider changes or disappears, the failure mode is a linker error rather than a compile failure in this header.
- Runtime/debug signal:
  - Dump APIs imply existing GCC dump-driven debugging workflows; if signatures drift, debug-only builds or dump-enabled investigation paths would catch it.
- Integration signal from implementation:
  - The `.cc` file shows active use of `contains_abnormal_ssa_name_p`, `expr_invariant_in_loop_p`, `may_be_nonaddressable_p`, and `tree_ssa_iv_optimize`, confirming the declarations are not stale API surface.
