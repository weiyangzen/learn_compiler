# Research: sources/gcc/gcc/sparseset.cc

## Purpose
Provides the mutable implementation of GCC’s sparse-set abstraction: allocation, deletion, copying, intersection, difference, union, and equality testing.

## Important APIs/Data Structures
- `sparseset_alloc` allocates one object containing the header plus both dense and sparse arrays.
- `sparseset_clear_bit` removes an element while preserving iteration safety.
- `sparseset_copy`, `sparseset_and`, `sparseset_and_compl`, `sparseset_ior`, and `sparseset_equal_p` implement the core set algebra.
- `sparseset_swap` is a local helper for maintaining dense/sparse consistency during deletion under active iteration.

## Control Flow
Allocation computes one combined byte size, allocates it with `XNEWVAR`, points `dense` and `sparse` into the embedded trailing array, and clears the set. Removal first checks membership; if the set is currently being iterated and the removed element is at or before the current iterator position, it adjusts iteration state and may swap entries so the outer iteration remains valid. Set-algebra routines special-case aliasing (`d == a`, `d == b`, `a == b`) to avoid invalid in-place updates and to minimize work by iterating the smaller set when appropriate.

## Dependencies
Depends on `sparseset.h` for the public representation and inline helpers, and on GCC allocation/assertion support from `config.h` and `system.h`. Valgrind annotations are used during allocation to suppress expected sparse-array false positives.

## Integration Points
This implementation backs clients that use the inline API from `sparseset.h` plus the `EXECUTE_IF_SET_IN_SPARSESET` iteration macro. The in-place operation support is important for passes that maintain worklists or dataflow sets while traversing them.

## Risks
Correctness depends on the dense and sparse arrays remaining perfectly synchronized; `sparseset_insert_bit` is therefore the critical primitive. Iteration-aware deletion is subtle and easy to break if future edits bypass `sparseset_clear_bit`. Memory use scales with the entire universe size, not current population, so misuse on large dense universes would be expensive.

## Test/Build Signals
This file has no embedded selftests. Build confidence comes from extensive inline assertions in the header and from downstream passes that rely on iteration-safe deletion semantics.
