# Research: sources/cmake/Utilities/cmcurl/lib/uint-spbset.h

## Purpose
Declares a sparse bitset API for `uint32_t` values, optimized for cases where few values are stored and they may be clustered.

## Important APIs/data structures
- Chunk geometry macros:
  - `CURL_UINT32_SPBSET_CH_SLOTS` = 4
  - `CURL_UINT32_SPBSET_CH_MASK` = 255
- `struct uint32_spbset_chunk`:
  - linked-list node
  - 4 `uint64_t` slots
  - aligned `offset`
- `struct uint32_spbset`:
  - embedded `head` chunk
  - debug marker
- Lifecycle and operations:
  - `Curl_uint32_spbset_init()`
  - `Curl_uint32_spbset_destroy()`
  - `Curl_uint32_spbset_count()`
  - `Curl_uint32_spbset_add()`
  - `Curl_uint32_spbset_remove()`
  - `Curl_uint32_spbset_contains()`
  - `Curl_uint32_spbset_first()`
  - `Curl_uint32_spbset_next()`

## Control flow
The interface mirrors the dense bitset API but drops explicit resizing because the sparse structure can represent any `uint32_t` value on demand. Iteration semantics are the same mutation-tolerant first/next contract described in the comments.

## Dependencies
- Includes `curl_setup.h`.
- Relies on `uint-spbset.c` for storage management and ordered chunk traversal.

## Integration points
- Serves as the sparse alternative to `uint-bset.h`; the header comments explicitly position it that way.
- The shared first/next iteration contract makes it easier for callers to switch representations if needed.

## Risks
- The public struct layout exposes chunk internals, so in-tree callers could depend on representation details instead of treating it as opaque.
- Because the set can represent the full `uint32_t` space, unbounded insertion can grow the linked structure significantly if values are far apart.

## Test/build signals
- No direct tests in the header.
- The chunk macros are part of the representation contract and affect interoperability with the implementation.
