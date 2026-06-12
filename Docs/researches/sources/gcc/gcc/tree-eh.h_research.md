# Research: sources/gcc/gcc/tree-eh.h

## Purpose
This header exposes the public tree/GIMPLE exception-handling API used across GCC middle-end passes. It declares helpers for recording EH landing pads, creating and redirecting EH edges, analyzing trapping/throwing behavior, cleaning duplicated EH metadata, and verifying CFG/EH consistency.

## Important APIs/Data Structures
- Opaque EH region handle:
  - `typedef struct eh_region_d *eh_region`
- Statement/landing-pad mapping API:
  - `add_stmt_to_eh_lp`
  - `remove_stmt_from_eh_lp_fn`
  - `remove_stmt_from_eh_lp`
  - `lookup_stmt_eh_lp_fn`
  - `lookup_stmt_eh_lp`
- CFG edge operations:
  - `make_eh_dispatch_edges`
  - `make_eh_edge`
  - `redirect_eh_edge`
  - `redirect_eh_dispatch_edge`
- Analysis helpers:
  - `operation_could_trap_helper_p`
  - `operation_could_trap_p`
  - `access_in_bounds_of_type_p`
  - `tree_could_trap_p`
  - `rewrite_to_non_trapping_overflow`
  - `stmt_could_throw_p`
  - `stmt_can_throw_external`
  - `stmt_can_throw_internal`
- Maintenance helpers:
  - `maybe_clean_eh_stmt*`
  - `maybe_duplicate_eh_stmt*`
  - `maybe_remove_unreachable_handlers`
  - `unsplit_eh_edges`
- Verification helpers:
  - `verify_eh_edges`
  - `verify_eh_dispatch_edge`

## Control Flow
- Client passes include this header to preserve EH metadata when cloning, replacing, or deleting GIMPLE statements.
- EH CFG constructors and redirectors are used after lowering or block splitting to keep exceptional successors synchronized with statement metadata.
- Analysis predicates let optimizers decide whether a statement needs EH treatment before attempting code motion or deletion.

## Dependencies
- Requires GCC tree, GIMPLE, CFG, and poly-int types from the surrounding include context.
- The concrete behavior is implemented in `tree-eh.cc`.

## Integration Points
- Forms the API boundary between `tree-eh.cc` and the rest of GCC’s middle end.
- Particularly relevant to passes that duplicate statements, lower builtins, reshape control flow, or need to prove an operation cannot trap.

## Risks
- Many APIs have subtle preconditions: current function vs explicit function, sign-encoded landing-pad numbers, and synchronization with CFG updates.
- Because the handle type is opaque here, misuse often appears as behavioral bugs rather than compile-time errors.

## Test/Build Signals
- Build signal: wide inclusion across EH-aware middle-end passes means declaration drift in this header causes broad compile failures.
- Runtime signal: preserved EH edges and metadata after transformations indicate callers are using this API correctly.
