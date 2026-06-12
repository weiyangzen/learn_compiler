# Research: sources/gcc/gcc/tree-ssa-propagate.h

## Purpose
`tree-ssa-propagate.h` declares the public interface for GCC's SSA propagation framework. It defines the propagation result lattice used by clients, exposes helper APIs for legal SSA/copy propagation rewrites, and provides two extensible base classes: one for executable-edge/SSA-edge simulation (`ssa_propagation_engine`) and one for substitution-and-fold passes (`substitute_and_fold_engine`).

## Important APIs and Data Structures
- `prop_set_simulate_again(gimple *, bool)` and `prop_simulate_again_p(gimple *)` store the engine's revisit flag in `gimple_visited_p`. This is a compact per-statement contract used by the implementation in the `.cc` file.
- `enum ssa_prop_result` is the key protocol between a client visitor and the propagation engine:
  - `SSA_PROP_NOT_INTERESTING`
  - `SSA_PROP_INTERESTING`
  - `SSA_PROP_VARYING`
- Helper rewrite/legality declarations:
  - `move_ssa_defining_stmt_for_defs`
  - `stmt_makes_single_store`
  - `may_propagate_copy`
  - `may_propagate_copy_into_stmt`
  - `propagate_value`
  - `replace_exp`
  - `propagate_tree_value`
  - `propagate_tree_value_into_stmt`
- `class ssa_propagation_engine` is the abstract simulation interface. Clients must override `visit_stmt(gimple *, edge *, tree *)` and `visit_phi(gphi *)`, then call `ssa_propagate()`. Internal execution details are intentionally private (`simulate_stmt`, `simulate_block`).
- `class substitute_and_fold_engine : public range_query` is a higher-level abstraction for passes that already know replacement values/ranges and want a generic dominator walk plus folding support. It requires an override for `value_of_expr` and offers overridable hooks such as `value_on_edge`, `value_of_stmt`, `range_of_expr`, `fold_stmt`, `pre_fold_bb`, `post_fold_bb`, `pre_fold_stmt`, and `post_new_stmt`.
- `fold_all_stmts` is a policy flag allowing clients like VRP-style users to request unconditional folding attempts after propagation.

## Control Flow
The header itself contains only declarations and inline helpers, but it defines two separate usage flows.

For simulation-based propagation, a client subclasses `ssa_propagation_engine`, implements the two visitors, prepares statement revisit flags and SSA def-use information, and invokes `ssa_propagate()`. The implementation then drives control flow from the visitor return values in terms of executable edges and revisited SSA uses.

For substitution/folding, a client subclasses `substitute_and_fold_engine`, provides `value_of_expr`, optionally overrides edge/statement/range/folding hooks, and calls `substitute_and_fold(basic_block = NULL)`. The implementation uses those hooks while walking dominators, replacing uses, folding statements, and optionally propagating constants into successor PHI arguments with `propagate_into_phi_args`.

## Dependencies
- Includes `value-query.h`, so `substitute_and_fold_engine` is part of GCC's range-query/value-query ecosystem rather than a standalone utility.
- Uses GCC middle-end types such as `gimple`, `gphi`, `edge`, `tree`, `gimple_stmt_iterator`, `basic_block`, and `vrange`, all expected to be available through surrounding includes in translation units that consume this header.

## Integration Points
- The header is the direct contract used by optimization passes that need a generic SSA simulator or a generic substitution/folding driver.
- Because `substitute_and_fold_engine` inherits from `range_query`, clients can integrate scalar value propagation with range reasoning without inventing a separate traversal API.
- The rewrite helpers exported here are reused outside the engine classes, so the header also serves as a shared legality boundary for passes that need propagation primitives without adopting the entire engine.

## Risks
- The revisit mechanism overloads the generic GIMPLE visited bit. That is efficient, but it means callers and maintainers must understand that the bit is part of the propagation protocol and may conflict conceptually with other traversal uses if state is not initialized carefully.
- `ssa_prop_result` is intentionally small; clients must encode all interesting semantics through the output edge/tree pointers and the three return values. Misunderstanding that protocol will produce silent under-propagation or overly conservative executable-edge marking.
- `substitute_and_fold_engine` exposes many optional hooks. That flexibility is useful, but it also means client behavior can become hard to reason about if hooks interact in inconsistent ways, especially around folding order and range/value queries.

## Test/Build Signals
- This header exposes no direct tests, but checking-enabled builds will exercise the contracts in the `.cc` implementation through assertions on propagation legality and engine invariants.
- Successful integration requires that translation units including this header also satisfy the type and API expectations of `range_query` and GCC's GIMPLE/SSA infrastructure; breakage will show up as compile-time interface mismatches or runtime checking failures in users of `ssa_propagate()` and `substitute_and_fold()`.
