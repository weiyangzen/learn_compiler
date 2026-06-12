# Research: sources/gcc/gcc/gimple-walk.cc

## Purpose

`gimple-walk.cc` implements the concrete traversal engine for pre-SSA GIMPLE statement trees and nested statement sequences. Its job is to let passes visit statements, tree operands, and embedded sub-statements through callback hooks while preserving enough traversal state to support mutation, early exit, and context-sensitive operand handling.

The file complements `gimple-walk.h`: the header defines the traversal state and callback types, while this implementation performs the actual iteration over `gimple_seq`, per-statement operand dispatch, nested-region descent, and specialized load/store/address discovery helpers.

## Important APIs and data structures

- `gimple *walk_gimple_seq_mod (gimple_seq *pseq, walk_stmt_fn callback_stmt, walk_tree_fn callback_op, walk_stmt_info *wi)`
  Walks a mutable statement sequence in-place. It stops early if either callback returns a non-null `tree`, stores that result in `wi->callback_result`, and carefully handles the case where a callback removes the current statement.
- `gimple *walk_gimple_seq (gimple_seq seq, ...)`
  Wrapper around `walk_gimple_seq_mod` that asserts the callbacks did not replace the sequence head.
- `tree walk_gimple_op (gimple *stmt, walk_tree_fn callback_op, walk_stmt_info *wi)`
  Core operand dispatcher. It switches on `gimple_code` and visits tree operands with `walk_tree`, updating `walk_stmt_info` flags such as `is_lhs` and `val_only`.
- `tree walk_gimple_stmt (gimple_stmt_iterator *gsi, walk_stmt_fn callback_stmt, walk_tree_fn callback_op, walk_stmt_info *wi)`
  Top-level per-statement traversal entry. It invokes the statement callback, optionally walks operands, then recursively descends into substatement-bearing nodes like `GIMPLE_BIND`, `GIMPLE_TRY`, OpenMP constructs, `GIMPLE_TRANSACTION`, `GIMPLE_ASSUME`, and `GIMPLE_WITH_CLEANUP_EXPR`.
- `bool walk_stmt_load_store_addr_ops (...)`
  Secondary analysis helper that classifies statement operands into loads, stores, and address-taken uses, calling client callbacks with both the base object and the original operand.
- `bool walk_stmt_load_store_ops (...)`
  Thin wrapper that disables address callbacks for clients that only care about loads and stores.
- `walk_stmt_info`
  Not defined here, but this file relies on its mutable state fields: `gsi`, `stmt`, `pset`, `callback_result`, `val_only`, `is_lhs`, `want_locations`, and `removed_stmt`.
- `gimple_stmt_iterator`
  The traversal cursor for both linear sequences and nested block bodies.

## Control flow

`walk_gimple_seq_mod` is the outer driver. It iterates a `gimple_seq` using `gsi_start`, calls `walk_gimple_stmt` for each element, records the first non-null callback return, and advances carefully only when the current statement has not been removed. That `removed_stmt` handshake is central to safe mutation during traversal.

`walk_gimple_stmt` has a three-phase structure:

1. Initialize traversal state in `walk_stmt_info`, including `input_location` when `want_locations` is set.
2. Invoke `callback_stmt`. If the callback reports `handled_ops`, traversal does not inspect operands or substatements. If the callback removed the statement, traversal stops for that node.
3. Invoke `walk_gimple_op` for tree operands, then recurse into nested statement sequences for codes that own bodies or handlers.

`walk_gimple_op` is largely a large `switch (gimple_code (stmt))`. It has custom cases for operand-rich or layout-sensitive nodes:

- `GIMPLE_ASSIGN` treats RHS and LHS differently and updates `val_only`/`is_lhs`.
- `GIMPLE_CALL` visits chain, callee, arguments, and optional LHS in a deliberate order.
- `GIMPLE_ASM` delegates to `walk_gimple_asm`, which parses constraints to decide whether operands need lvalue treatment.
- `GIMPLE_PHI` is handled explicitly because it is not represented as `GSS_WITH_OPS`.
- Many OpenMP forms are handled with code-specific operand accessors.
- Other `GSS_WITH_OPS`/`GSS_WITH_MEM_OPS` statements fall back to generic operand iteration.

The load/store helper path is separate from the general walker. `walk_stmt_load_store_addr_ops` pattern-matches statement categories such as single assignments, calls, inline asm, returns, PHIs, and gotos; canonicalizes operands to a base object via `get_base_loadstore`; and reports semantic roles to client callbacks.

## Dependencies

- GCC IR and tree infrastructure: `tree.h`, `gimple.h`, `stmt.h`
- Iterator support: `gimple-iterator.h`
- Traversal callback substrate: `walk_tree`
- Inline asm constraint parsing from backend support: `parse_output_constraint`, `parse_input_constraint`
- Generic containers: `hash_set<tree>`
- OpenMP/GIMPLE accessor families exposed by `gimple.h`

The file is tightly coupled to the exact operand layouts and accessor APIs for many GIMPLE statement subclasses. Changes in tuple layout or new statement kinds require coordinated updates here.

## Integration points

- Passes that need pre-SSA whole-statement rewriting or inspection call `walk_gimple_seq`, `walk_gimple_seq_mod`, or `walk_gimple_stmt`.
- Tree-level transformations plug in through the `walk_tree_fn` callback path.
- Statement-level transformations that may replace or delete nodes use `walk_stmt_fn` plus `walk_stmt_info::removed_stmt`.
- Alias, nullability, and memory-effect analyses can use `walk_stmt_load_store_addr_ops` and `walk_stmt_load_store_ops` rather than re-decoding each GIMPLE form.
- `gimple.cc` consumes the load/store walker indirectly through helpers like `gimple_ior_addresses_taken` and non-null inference logic.

## Risks

- The file depends on exhaustive `switch` coverage for many `gimple_code` variants. Newly added statement kinds can silently become under-walked if this file is not updated.
- `walk_stmt_info` flags (`val_only`, `is_lhs`, `removed_stmt`) are mutable shared state. Incorrect callback discipline can produce subtle operand rewriting bugs.
- `walk_gimple_seq` asserts that sequence head identity is preserved; callers that mutate head structure must use the `_mod` variant.
- Inline asm handling is constraint-sensitive. Misparsing or stale assumptions about constraints could misclassify lvalue vs value requirements.
- The walker is explicitly documented as pre-SSA oriented. Using it in later SSA-based analyses can bypass the more precise operand interfaces GCC expects after SSA formation.

## Test/build signals

- This file includes no local selftests.
- Build-time signals are mostly compile/link coverage: the implementation references many accessors and enum cases, so tuple layout or API mismatches should fail compilation.
- Runtime confidence comes from downstream GCC passes using these walkers successfully; breakage is more likely to surface as miscompilations or missed optimizations than as direct unit-test failures.
- The `gcc_assert` checks around callback result storage and substatement assumptions provide some debug-build detection for misuse.
