# Research: sources/cmake/Utilities/cmlibarchive/libarchive/xxhash.c

## Purpose
This file embeds a compact xxHash32 implementation for libarchive and exports it through the internal `__archive_xxhash` function table. When the required dependency gate is absent, it instead exports a stub table of `NULL` pointers.

## Important APIs/Data Structures
- `XXH32(const void *input, unsigned int len, U32 seed)`: one-shot xxHash32.
- Streaming API:
  - `XXH32_init`
  - `XXH32_update`
  - `XXH32_digest`
  - `XXH32_resetState`
  - `XXH32_intermediateDigest`
- `struct XXH_state32_t`: streaming hash state containing total length, seed, four stripe accumulators, buffered tail bytes, and tail size.
- Low-level helpers:
  - `XXH_readLE32_align`, `XXH_readLE32`
  - `XXH32_endian_align`
  - `XXH32_update_endian`
  - `XXH32_intermediateDigest_endian`
- Exported symbol: `const struct archive_xxhash __archive_xxhash`.

## Control Flow
1. The real implementation is compiled only when `HAVE_LIBLZ4` is defined; otherwise the file emits a stub vtable with all members `NULL`.
2. One-shot hashing uses `XXH32`, which detects CPU endianness and, when allowed, alignment to pick an optimized read path into `XXH32_endian_align`.
3. `XXH32_endian_align` processes 16-byte stripes into four accumulators, mixes remaining 4-byte lanes and trailing bytes, then applies the final avalanche.
4. Streaming mode allocates and initializes `struct XXH_state32_t` in `XXH32_init`.
5. `XXH32_update` dispatches to `XXH32_update_endian`, which first fills any buffered partial block, then processes full 16-byte stripes, and finally stores leftover bytes in the state's `memory` buffer.
6. `XXH32_digest` computes the final mixed value via `XXH32_intermediateDigest` and frees the allocated state.

## Dependencies
- Internal wrapper definition from `archive_xxhash.h`.
- Standard `malloc`, `free`, and `memcpy`.
- Compile-time architecture/compiler macros for inlining, byte-swapping, alignment, and undefined-behavior sanitizer suppression.
- The feature gate is unexpectedly `HAVE_LIBLZ4`, indicating xxHash availability is treated as coupled to an LZ4-related build option in this vendored tree.

## Integration Points
- The exported `__archive_xxhash` table is consumed by other libarchive code that wants optional xxHash support without directly depending on upstream symbols.
- The stub-table fallback lets callers probe availability at runtime by checking for non-`NULL` function pointers.

## Risks
- The `HAVE_LIBLZ4` gate is non-obvious for an xxHash implementation and could disable hashing even when the source exists, depending on how the build system defines the macro.
- `XXH32_digest` frees the state object, so callers must treat digest as terminal; reusing the pointer afterward is invalid.
- This is an embedded copy of an older upstream implementation, so security/performance/portability fixes in newer xxHash releases will not be inherited automatically.
- The code contains several architecture-specific fast paths and packing assumptions that deserve cross-platform testing.

## Test/Build Signals
- Builds with `HAVE_LIBLZ4` should export a populated `__archive_xxhash`; without it, tests should observe all `NULL` entries.
- Golden tests can validate one-shot and streaming digests on known inputs, including short inputs, 16-byte boundaries, and unaligned buffers.
- Cross-endian or sanitizer builds are useful because the code contains explicit endianness and UB-suppression paths.
