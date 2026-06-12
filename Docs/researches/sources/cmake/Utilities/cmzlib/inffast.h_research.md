# Research: sources/cmake/Utilities/cmzlib/inffast.h

## Purpose
`inffast.h` is the minimal internal declaration header for the fast inflate decoder entry point implemented in `inffast.c`.

## Important APIs/data structures
- Declares one internal function: `void ZLIB_INTERNAL inflate_fast(z_streamp strm, unsigned start);`.
- Uses `z_streamp` from zlib core headers via transitive includes in consumers.

## Control flow
- The header itself has no runtime control flow. Its role is to let `inflate.c` call the optimized decoder once the generic inflater has established the required preconditions.

## Dependencies
- Depends on the zlib type system and hidden-visibility macro definitions established elsewhere.
- Consumed by `inflate.c` and implemented by `inffast.c`.

## Integration points
- This declaration is the compile-time seam between the generic inflate state machine and the optimized inner decode loop.
- Any signature mismatch between `inflate.c` and `inffast.c` would surface here first.

## Risks
- Small as it is, this header is still private API. Changes to the function signature require coordinated edits across the inflater implementation.
- The `start` parameter is non-obvious without reading `inflate.c`/`inffast.c`; misuse by a new caller would violate fast-path assumptions.

## Test/build signals
- Successful compilation of `inflate.c` against `inffast.c` is the main signal.
- Fast-path behavior is validated indirectly by inflate regression tests and performance tests rather than by this header alone.
