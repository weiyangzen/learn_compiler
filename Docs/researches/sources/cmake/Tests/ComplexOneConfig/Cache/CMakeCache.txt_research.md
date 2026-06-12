# Research: sources/cmake/Tests/ComplexOneConfig/Cache/CMakeCache.txt

## Purpose
This file belongs to the one-config Complex cache-loading fixture used by load_cache checks and captures cache values that the Complex fixture can reload with `load_cache()`.

## Important APIs/data structures
- `CACHE_TEST_VAR1` (STRING)
- `CACHE_TEST_VAR2` (FILEPATH)
- `CACHE_TEST_VAR3` (BOOL)
- `CACHE_TEST_VAR_EXCLUDED` (BOOL)
- `CACHE_TEST_VAR_INTERNAL` (INTERNAL)

## Control flow
- The file is declarative rather than executable; CMake parses it linearly when `load_cache()` or a GUI/editor reads the cache entries.

## Dependencies
- Depends on CMake cache syntax and on callers using the file as a cache source, not as a script.

## Integration points
- Referenced by the top-level Complex fixture through `load_cache()` and by any tooling that inspects the one-config build cache snapshot.

## Risks
- Stale or platform-specific cached paths can make the snapshot misleading if it is treated as a live configuration instead of test data.

## Test/build signals
- The presence and parseability of expected cache keys is the main signal; malformed lines would break `load_cache()` behavior.
