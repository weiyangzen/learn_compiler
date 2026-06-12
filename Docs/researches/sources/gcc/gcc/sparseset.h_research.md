# Research: sources/gcc/gcc/sparseset.h

## Purpose
Defines GCC’s sparse-set data structure and its constant-time inline operations for fixed-universe integer sets.

## Important APIs/Data Structures
- `struct sparseset_def` stores `dense`, `sparse`, `members`, `size`, iteration state, and trailing storage `elms`.
- `SPARSESET_ELT_TYPE` is `unsigned int`, fixing the element type across the API.
- Inline operations include `sparseset_clear`, `sparseset_cardinality`, `sparseset_size`, `sparseset_bit_p`, `sparseset_insert_bit`, `sparseset_set_bit`, `sparseset_pop`, and iterator helpers.
- `EXECUTE_IF_SET_IN_SPARSESET` is the main traversal macro.

## Control Flow
The header’s core invariant is the Briggs-Torczon dense/sparse relationship: if `e` is in the set, then `dense[sparse[e]] == e`. Membership checks read `sparse[e]` and validate it against `members`. Insertion appends to the dense stack and writes the back-pointer into `sparse`. Iteration is stateful: `sparseset_iter_init`, `sparseset_iter_p`, `sparseset_iter_elm`, and `sparseset_iter_next` cooperate with deletion logic in `sparseset.cc`.

## Dependencies
Relies on GCC assertion macros such as `gcc_checking_assert`, standard `free`, and whichever translation unit includes it to provide basic GCC support headers.

## Integration Points
This header is the contract consumed by sparse dataflow and worklist code. The external functions declared here are implemented in `sparseset.cc`, while most hot-path operations are inline to reduce overhead in optimization passes.

## Risks
The set cannot be resized, so callers must know the universe size up front. The iteration protocol is specialized: removing elements during `EXECUTE_IF_SET_IN_SPARSESET` is supported, but arbitrary structural edits outside the intended helpers would violate iterator assumptions. Using `unsigned int` as the element domain can also be a limitation for very large universes.

## Test/Build Signals
There are no selftests in this header. The main verification hooks are the checking assertions on bounds and the documented complexity/invariant model that downstream implementations assume.
