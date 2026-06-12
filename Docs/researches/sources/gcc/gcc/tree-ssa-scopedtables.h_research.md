# Research: sources/gcc/gcc/tree-ssa-scopedtables.h

## Purpose
This header declares the unwindable scoped tables used by SSA dominator optimizations to track available expressions, conditional facts, and const/copy equivalences while walking nested dominance scopes. It provides the compact expression model and the stack-based APIs that let clients add facts on entry to a scope and reliably roll them back on exit.

## Important APIs/Data Structures
- `expr_kind`: discriminates the supported canonical expression forms:
  - `EXPR_SINGLE`
  - `EXPR_UNARY`
  - `EXPR_BINARY`
  - `EXPR_TERNARY`
  - `EXPR_CALL`
  - `EXPR_PHI`
- `hashable_expr`: normalized RHS container with a `tree type`, a `kind`, and a union covering single-value expressions, unary/binary/ternary ops, calls, and PHIs.
- `cond_equivalence`: records a known boolean condition and the tree constant representing its known truth value.
- `expr_hash_elt`: heap-owned hash-table entry class storing:
  - `m_expr`: canonicalized RHS
  - `m_lhs`: SSA value or other result tree
  - `m_vop`: virtual operand identifying the relevant memory state
  - `m_hash`: cached hash
  - `m_stamp`: unique identity used when unwinding table entries
  - public helpers `vop()`, `lhs()`, `expr()`, `stamp()`, `hash()`, and `print()`
- `expr_elt_hasher`: `pointer_hash` adapter for `expr_hash_elt`, including custom equality and deletion.
- `avail_exprs_stack`: scoped wrapper over a hash table of available expressions.
  - `push_marker()`
  - `pop_to_marker()`
  - `record_expr(...)`
  - `lookup_avail_expr(...)`
  - `record_cond(...)`
  - internal `simplify_binary_operation(...)`
- `const_and_copies`: scoped wrapper over `SSA_NAME_VALUE` state.
  - `push_marker()`
  - `pop_to_marker()`
  - `record_const_or_copy(tree, tree)`
  - `record_const_or_copy(tree, tree, tree)`
  - internal `record_const_or_copy_raw(...)`
- Edge-condition helpers:
  - `initialize_expr_from_cond`
  - `record_conditions`

## Control Flow
1. A client creates an `avail_exprs_stack` around a shared `hash_table<expr_elt_hasher>` and creates a `const_and_copies` stack for SSA value bindings.
2. Entering a new dominance scope pushes a marker on one or both stacks.
3. As statements or edge conditions are processed, the client records expression facts, condition facts, or const/copy bindings into the active scope.
4. On lookup, the available-expression table can either answer with a dominating equivalent value or install a new record while preserving enough information for later rollback.
5. When traversal leaves the scope, `pop_to_marker()` unwinds every recorded mutation back to the previous marker, restoring the parent dominance context.

## Dependencies
- GCC tree and GIMPLE IR (`tree`, `gcall`, `gimple`).
- GCC hash-table and vector utilities (`hash_table`, `pointer_hash`, `vec`).
- `SSA_NAME_VALUE`-based value propagation in the surrounding optimizer.
- File-local diagnostics through `FILE *` printing and dump infrastructure used by the implementation.

## Integration Points
- The file header identifies these tables as support for "SSA dominator optimizations", so the primary consumers are dominance-order optimization passes rather than general-purpose data structures.
- `avail_exprs_stack` is coupled to a caller-owned expression hash table, allowing a pass to combine global deduplication with scope-local rollback.
- `const_and_copies` layers directly on top of `SSA_NAME_VALUE`, so its mutations integrate with GCC's existing SSA value-propagation machinery instead of defining a separate map.
- `record_conditions` and `initialize_expr_from_cond` provide a bridge from branch conditions or thread-edge facts into the same available-expression table used for ordinary expressions.

## Risks
- The API relies on strict marker discipline; forgetting a push or pop will leak incorrect facts across dominance scopes.
- `expr_hash_elt` owns heap storage for variable-size call/PHI argument arrays, so copy/destruction correctness is essential.
- The expression union is compact but manually managed; mismatches between `expr_kind` and the active union member would be hard to detect.
- The header prevents copying for the stack classes and assignment for `expr_hash_elt`, signaling that naïve value semantics would be unsafe.
- Because `const_and_copies` mutates global SSA name value state, misuse can affect unrelated optimization logic beyond the local caller.

## Test/Build Signals
- This header is part of the compile-time interface for tree SSA dominance optimizations; signature or type regressions would produce immediate build failures in its consumers.
- The `print()` hook and scoped rollback APIs suggest debugging and dump-based validation are core to verifying optimizer behavior.
- The split between table interfaces and helper functions implies indirect runtime coverage from passes that perform DOM-like simplification, expression lookup, and edge-condition reasoning.
- Since the data structures encode copy/ownership rules explicitly, memory-safety regressions would likely show up under GCC self-tests or long-running bootstrap/regression builds rather than in isolated unit tests.
