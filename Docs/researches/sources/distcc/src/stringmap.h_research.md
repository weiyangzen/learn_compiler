# Research: sources/distcc/src/stringmap.h

## Purpose
Defines the suffix-based string map structure used for compiler command remapping and lookup.

## Important APIs/data structures
- `stringmap_t` contains an array of `{ key, value }` pairs, an element count `n`, and the suffix-match depth `numFinalWordsToMatch`.
- `stringmap_load()` and `stringmap_lookup()` are the full public API.

## Control flow
No runtime logic is present here. The header documents the core matching rule: comparisons can be performed on the last N path words separated by `/`.

## Dependencies
This header is self-contained and uses only plain C types.

## Integration points
Included by `serve.c` and any future code that needs to load a path-suffix map from disk.

## Risks
The type exposes raw heap-owned `char *` fields, so ownership and cleanup policy are left entirely to callers and the implementation. There is no delete/free API in the public surface.

## Test/build signals
Compile success is trivial. Functional confidence comes from `stringmap.c` behavior and its embedded test examples.
