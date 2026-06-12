# Research: sources/gcc/libgcc/generic-morestack.h

## Purpose
`generic-morestack.h` is the small internal header shared by the split-stack runtime sources. It exposes only the common declarations needed by `generic-morestack.c` and `generic-morestack-thread.c`.

## Important APIs/data structures
- Forward declaration: `struct stack_segment`.
- Shared thread-local segment head: `extern __thread struct stack_segment *__morestack_segments`.
- Failure hook: `__morestack_fail`.
- Segment release hook: `__morestack_release_segments`.
- Target initialization hook: `__stack_split_initialize`.

## Control flow
- There is no runtime logic in this header.
- The declarations define the cross-file contract used by the pthread wrapper and the core split-stack allocator.

## Dependencies
- Assumes a compilation environment that supports thread-local storage and the split-stack runtime types from `generic-morestack.c`.
- Depends on standard `size_t` visibility through includers’ headers rather than including it directly here.

## Integration points
- Included by `generic-morestack-thread.c` so it can access segment cleanup and initialization hooks without duplicating declarations.
- Keeps the split-stack runtime internals scoped to libgcc rather than exposing a public installed header.

## Risks
- Because it is intentionally minimal, includers must already provide prerequisite type definitions like `size_t`; misuse outside the intended source files would be brittle.
- Any signature drift between this header and the implementation files would break split-stack integration quickly.

## Test/build signals
- The main signal is that both split-stack source files compile and link cleanly against the shared declarations.
- There is no standalone runtime behavior to test.
- Signature mismatches or TLS support problems would surface during compilation/linking.
