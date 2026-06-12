# Research: sources/gcc/gcc/gimple-iterator.h

## Purpose
`gimple-iterator.h` defines the iterator abstractions and inline traversal helpers for GIMPLE statement sequences and PHI lists. It is the lightweight API layer that passes use to walk and mutate GIMPLE while delegating actual editing mechanics to `gimple-iterator.cc`.

## Important APIs/data structures
- `struct gimple_stmt_iterator`: holds `ptr`, `seq`, and `bb`.
- `struct gphi_iterator`: typed wrapper over `gimple_stmt_iterator` for PHIs.
- `enum gsi_iterator_update`:
  - `GSI_NEW_STMT`
  - `GSI_LAST_NEW_STMT`
  - `GSI_SAME_STMT`
  - `GSI_CONTINUE_LINKING`
- Construction helpers:
  - `gsi_start`, `gsi_last`, `gsi_end`
  - `gsi_start_bb`, `gsi_last_bb`, `gsi_end_bb`
  - `gsi_start_edge`, `gsi_start_phis`, `gsi_for_stmt`, `gsi_for_phi`
- Traversal helpers:
  - `gsi_next`, `gsi_prev`
  - `gsi_after_labels`
  - `gsi_next_nondebug`, `gsi_prev_nondebug`
  - `gsi_start_nondebug[_bb]`
  - `gsi_start_nondebug_after_labels_bb`
  - `gsi_last_nondebug_bb`
  - `gsi_next_nonvirtual_phi`, `gsi_start_nonvirtual_phis`
- Query helpers:
  - `gsi_end_p`, `gsi_one_before_end_p`, `gsi_one_nondebug_before_end_p`
  - `gsi_stmt`, `gsi_bb`, `gsi_seq`
  - `gimple_seq_nondebug_singleton_p`
- Declarations for all mutators implemented in `gimple-iterator.cc`.

## Control flow
This header mostly provides inline construction and traversal logic:
1. Iterator constructors initialize `ptr`, `seq`, and `bb`.
2. Traversal helpers advance or rewind linked-list pointers directly.
3. Specialized helpers skip labels, debug statements, or virtual PHIs.
4. Mutation APIs are declared here but implemented out of line.

The main behavioral contract is that iterators may point at a statement or at the logical “end” (`ptr == NULL`) while still carrying sequence/basic-block context for insertion.

## Dependencies
- Depends on core GIMPLE and CFG types such as `gimple`, `gphi`, `gimple_seq`, `basic_block`, `edge`, and `tree`.
- Its inline helpers assume GCC’s linked-list representation of `gimple_seq_node` and statement classification helpers like `is_gimple_debug` and `virtual_operand_p`.

## Integration points
- Every GIMPLE pass that walks or edits statements includes this header directly or indirectly.
- Its update-mode enum is consumed by builder/folder APIs such as those declared in [gimple-fold.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/gimple-fold.h).
- The distinction between statement iterators and PHI iterators is important for passes that manipulate SSA form around headers and edge splits.

## Risks
- Because many helpers are inline and low-level, misuse propagates widely and may not fail immediately.
- End-iterator semantics are subtle: `ptr == NULL` can mean “after last” but still allow insertion through stored sequence/block context.
- Debug-skipping helpers can change pass behavior materially if callers assume they are traversing every statement.
- The API is thin over raw IR internals, so it offers little protection against invalid cross-sequence or stale-iterator use.

## Test/build signals
- There is no standalone runtime logic beyond inlines; build-time validation comes from type-checking and heavy use across the compiler.
- Correctness is indirectly signaled by the success of client passes and by SSA/CFG verification after iterator-based mutations.
- The numerous inline helpers for debug/nondebug/phi traversal suggest regression coverage should include these corner traversal modes, especially around empty blocks and label-only blocks.
