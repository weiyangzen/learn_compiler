# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_random_private.h

## Purpose
Declares libarchive's private random-byte generation API.

## Important APIs/data structures
- Prototype: `int archive_random(void *buf, size_t nbytes);`
- Internal-use guard requiring `__LIBARCHIVE_BUILD`.

## Control flow
The header contains no runtime logic. It simply exposes the single random-fill function implemented in `archive_random.c`.

## Dependencies
- Requires `size_t` from prior includes and the internal build macro.

## Integration points
Any internal component needing random bytes can include this header and stay decoupled from platform-specific RNG details.

## Risks
The API is deliberately minimal, so callers have only a success/failure status and mutable buffer pointer; misuse is possible if failures are ignored. As a private header, it should not leak into external consumers.

## Test/build signals
Compilation against `archive_random.c` is the direct signal. Runtime confidence comes from whichever internal features actually consume random data and validate success handling.

