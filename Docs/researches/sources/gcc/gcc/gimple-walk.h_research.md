# Research: sources/gcc/gcc/gimple-walk.h

## Purpose

`gimple-walk.h` defines the public traversal contract for walking GIMPLE statements and their tree operands before SSA form. It introduces the shared traversal state structure, callback signatures, and exported entry points that `gimple-walk.cc` implements.

The header is intentionally small but important: it standardizes how GCC passes carry traversal context, signal statement removal or mutation, short-circuit a walk, and distinguish lvalue-sensitive from value-only operand positions.

## Important APIs and data structures

- `struct walk_stmt_info`
  Central traversal state object shared across callbacks. Key fields:
  - `gimple_stmt_iterator gsi`: current statement iterator.
  - `gimple *stmt`: current statement pointer.
  - `void *info`: opaque caller payload.
  - `hash_set<tree> *pset`: visited-node set for `walk_tree`.
  - `tree callback_result`: first non-null callback result returned through sequence walking.
  - `val_only`: whether the current operand position may only accept GIMPLE values.
  - `is_lhs`: whether traversal is currently visiting an assignment-like left-hand side.
  - `changed`: optional mutation flag for clients.
  - `want_locations`: whether traversal should synchronize `input_location`.
  - `removed_stmt`: callback-to-walker signal that the current statement was deleted.
- `typedef tree (*walk_stmt_fn) (gimple_stmt_iterator *, bool *, walk_stmt_info *)`
  Statement callback signature. The `bool *handled_ops` out-parameter lets the callback suppress default operand/substatement walking.
- `walk_gimple_seq_mod`
  Mutable sequence walk API.
- `walk_gimple_seq`
  Non-head-mutating sequence walk API.
- `walk_gimple_op`
  Operand-only walk API for one statement.
- `walk_gimple_stmt`
  Full statement walk API.
- `typedef bool (*walk_stmt_load_store_addr_fn) (gimple *, tree, tree, void *)`
  Callback signature for load/store/address classification helpers.
- `walk_stmt_load_store_addr_ops`
  Enumerates memory loads, stores, and address-taken uses in a statement.
- `walk_stmt_load_store_ops`
  Simpler load/store-only specialization.

## Control flow

The header itself contains no executable logic, but it defines the traversal protocol:

1. A client allocates and initializes `walk_stmt_info`.
2. The client passes statement and/or operand callbacks into one of the exported walk functions.
3. The implementation updates `walk_stmt_info` as traversal descends through statements and operands.
4. Callbacks can stop traversal by returning non-null `tree` values, mark a statement as removed via `removed_stmt`, or suppress default operand scanning through `handled_ops`.

The important design detail is that control decisions are split across callback return values and mutable state flags. That makes the API flexible, but it also means callers must follow the protocol carefully.

## Dependencies

- `gimple_stmt_iterator`, `gimple`, `gimple_seq`, and `tree` are provided by the surrounding GIMPLE and tree headers.
- `hash_set<tree>` is required when callers want deduplicated `walk_tree` behavior.
- `walk_tree_fn` is referenced but defined elsewhere in GCC tree-walking infrastructure.

This header is effectively an interface layer over multiple subsystems: GIMPLE tuple access, tree walking, and iterator-based statement sequencing.

## Integration points

- Optimization and lowering passes that need recursive statement/operand traversal include this header.
- Mutation-heavy pre-SSA transformations use `walk_stmt_info::removed_stmt` and `changed`.
- Consumers that only need memory access classification use `walk_stmt_load_store_addr_ops` or `walk_stmt_load_store_ops` without invoking the full recursive walker.
- `gimple.cc` and other IR utility code rely on these declarations to expose traversal helpers across GCC.

## Risks

- The API relies on convention more than type-level enforcement. For example, callbacks that return a value are expected to provide a non-null `walk_stmt_info` so the walker can store `callback_result`.
- The bitfield state in `walk_stmt_info` is compact but easy to misuse if callbacks forget to restore or respect context-sensitive flags.
- The header explicitly says this interface is useful only before SSA form. Using it as a general-purpose operand API later in the pipeline risks mismatched assumptions with SSA operand maintenance.
- Because `info` is an untyped `void *`, misuse is only caught by client discipline.

## Test/build signals

- There are no direct tests or inline assertions in the header.
- Build integrity is provided by broad inclusion across GCC passes: signature drift or missing declarations should fail compilation quickly.
- Runtime validation primarily comes from the implementation’s debug assertions in `gimple-walk.cc` and from the many clients that depend on these interfaces behaving consistently.
