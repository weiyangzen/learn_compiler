# Research: sources/gcc/gcc/tracer.h

## Purpose

`tracer.h` is the narrow public header for the tracer optimization pass. It exposes only the small set of helper functions that other GCC code may need without exposing the internals of the full tail-duplication algorithm.

## Important APIs/Data Structures

- `transform_duplicate(basic_block bb, basic_block bb2)`: duplicate `bb2` after `bb` in the CFG and return the new block.
- `ignore_bb_p(const_basic_block bb)`: report whether a block should be excluded from tracer analysis and duplication decisions.

The header defines no new structs or classes. It relies entirely on existing CFG types such as `basic_block` and `const_basic_block`.

## Control Flow

This header itself has no runtime flow. Its two declarations describe two distinct integration roles:

1. `ignore_bb_p` lets callers reuse the tracer pass's exclusion policy.
2. `transform_duplicate` lets callers reuse its block duplication helper without needing the rest of `tracer.cc`.

## Dependencies

- Requires GCC CFG type declarations for `basic_block` and `const_basic_block`.
- Runtime implementations live in `tracer.cc`.

## Integration Points

- Other optimization or CFG-manipulation code can call `transform_duplicate` when it needs tracer-compatible duplication behavior.
- Shared use of `ignore_bb_p` keeps block-selection policy consistent with the tracer pass instead of duplicating logic elsewhere.
- The header keeps the coupling surface small, which is appropriate for a pass implementation detail that still needs a few reusable hooks.

## Risks

- Because the API surface is minimal, callers must already understand CFG invariants and the side effects of block duplication; the header does not document ownership, SSA update requirements, or cleanup obligations.
- The declarations expose pass internals at function granularity, so changes in tracer semantics can ripple into any external users of these helpers.

## Test/Build Signals

- The main build signal is whether CFG-aware consumers compile against these declarations.
- Runtime validation is indirect: successful CFG transformations and cleanup in optimizer tests would confirm that callers and `tracer.cc` remain in sync.
