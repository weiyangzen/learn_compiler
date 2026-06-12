# Research: sources/gcc/gcc/value-pointer-equiv.cc

## Purpose
This file implements a context-aware pointer equivalence analyzer for SSA names during dominator-tree style walks over GIMPLE. It records when pointer SSA values are known to equal a specific invariant address and exposes that information to clients such as range-aware simplification.

## Important APIs/Data Structures
The main internal structure is `ssa_equiv_stack`, which maintains unwindable conditional replacements using a stack of `(name, previous value)` pairs and marker entries per basic block. The public-facing implementation is `pointer_equiv_analyzer`, with methods `enter`, `leave`, `visit_stmt`, `visit_edge`, `get_equiv`, `set_global_equiv`, and `set_cond_equiv`. The file also defines `pta_valueize`, a callback that combines range information from `gimple_ranger` with pointer-equivalence facts during constant folding.

## Control Flow
The analyzer is designed for a DOM walk. On `enter(bb)`, it pushes a scope marker, tries to infer global equivalence for PHI results whose arguments all resolve to the same invariant, and then inspects the single predecessor edge to import conditional pointer facts from `x == &foo` style branches. `visit_stmt` looks only at `GIMPLE_ASSIGN` statements that define pointer SSA names; it first tries direct RHS equivalence, then falls back to `gimple_fold_stmt_to_constant_1` with `pta_valueize` so folded results can still inherit pointer identities. `leave(bb)` unwinds conditional facts back to the last marker. `get_equiv` prefers global facts over conditional ones.

## Dependencies
The file depends on broad GIMPLE/SSA infrastructure, CFG helpers, domwalk usage patterns, range analysis through `gimple_ranger`, and constant-folding utilities. It assumes the walk order preserves dominance so conditional facts are valid within the active scope stack.

## Integration Points
This analyzer is meant to be called from a DOM walk or similar control-flow traversal. It integrates range information with pointer identity reasoning and can improve simplification of pointer comparisons, PHIs, and copied pointer values without performing a full alias analysis.

## Risks
The design is intentionally narrow. It only tracks pointer SSA names and invariants like `&foo`, not arbitrary aliasing relationships. The `visit_edge` logic only recognizes a specific branch form, so missed patterns reduce precision. The correctness risk is primarily scope management: if callers do not match `enter` and `leave` with the actual walk structure, stale conditional facts could leak into unrelated blocks.

## Test/Build Signals
There are no local selftests in this file. The main signals are compile success and improved or stable optimization behavior in passes that use the analyzer. Incorrect scope handling would likely show up as wrong folding or missed simplifications rather than immediate crashes.
