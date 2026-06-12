# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_xxhash.h

## Purpose
This internal header defines libarchive's minimal xxHash interface wrapper. It avoids exposing the full upstream API by publishing only the function-pointer table libarchive uses internally.

## Important APIs/Data Structures
- `XXH_errorcode`: two-value status enum, `XXH_OK` or `XXH_ERROR`.
- `struct archive_xxhash`: vtable-like structure containing four 32-bit hashing operations:
  - `XXH32`
  - `XXH32_init`
  - `XXH32_update`
  - `XXH32_digest`
- `extern const struct archive_xxhash __archive_xxhash`: the implementation instance exported by `xxhash.c`.

## Control Flow
The header itself has no runtime control flow. Its operational model is indirection:
1. Internal libarchive code includes this header.
2. At link time, `xxhash.c` provides `__archive_xxhash`.
3. Callers dispatch through the function pointers and can tolerate a build where the pointers are `NULL`.

## Dependencies
- Protected by `__LIBARCHIVE_BUILD`; it is intentionally not for external consumers.
- Depends on `xxhash.c` to supply the backing `__archive_xxhash` symbol.

## Integration Points
- Any code that wants optional xxHash support can key off the presence of non-`NULL` function pointers instead of compile-time symbol references.
- The wrapper isolates libarchive from direct dependency on upstream xxHash headers and naming.

## Risks
- The interface only exposes 32-bit xxHash, so any future need for xxHash64 or newer variants would require expanding this contract.
- Because the implementation can legally publish all-`NULL` pointers, callers must check availability before use.
- The function-pointer ABI is internal but rigid; mismatches between this header and `xxhash.c` would fail at compile time or misbehave at runtime.

## Test/Build Signals
- A build with `HAVE_LIBLZ4` should produce non-`NULL` function pointers from `xxhash.c`; without it, the table should resolve to `NULL` entries.
- Link and smoke tests should verify that code paths using xxHash behave correctly in both enabled and disabled builds.
