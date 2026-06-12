# Research: sources/cmake/Utilities/cmcurl/lib/uint-spbset.c

## Purpose
Implements a sparse bitset for arbitrary `uint32_t` values by storing ordered chunks of 256 bits each. It trades denser operations for better memory efficiency when only a small number of values are present across a large numeric space.

## Important APIs/data structures
- `struct uint32_spbset_chunk` from the header:
  - `offset` aligned to chunk size
  - `slots[4]` giving 256 bits per chunk
  - `next` pointer for ordered linked-list traversal
- `struct uint32_spbset`:
  - embedded `head` chunk
  - optional debug init marker
- Public functions:
  - `Curl_uint32_spbset_init()`
  - `Curl_uint32_spbset_destroy()`
  - `Curl_uint32_spbset_count()`
  - `Curl_uint32_spbset_add()`
  - `Curl_uint32_spbset_remove()`
  - `Curl_uint32_spbset_contains()`
  - `Curl_uint32_spbset_first()`
  - `Curl_uint32_spbset_next()`
- Internal helpers:
  - `uint32_spbset_get_chunk()`: lookup/insert ordered chunk by aligned offset
  - `uint32_spbset_chunk_first()` and `uint32_spbset_chunk_next()`
  - `uint32_spbset_clear()` exposed to unit tests

## Control flow
Initialization zeroes the structure and stamps debug state. Chunks are kept sorted by `offset`, and the embedded `head` chunk doubles as the first data chunk when needed.

`Curl_uint32_spbset_add()` calls `uint32_spbset_get_chunk(..., grow=true)`:
- If the matching chunk exists, it sets the corresponding bit.
- If not, it allocates and inserts a new chunk in offset order.

Membership and removal perform the same offset mapping without growth. Ordered iteration works in two stages:
- `first()` scans chunks from the head and returns the smallest set bit.
- `next()` increments the last value, aligns to its chunk offset, tries to find a higher bit in the same chunk, then scans subsequent chunks for their first set bit.

Destruction frees all heap-allocated chunks after the embedded head chunk.

## Dependencies
- Includes `uint-bset.h` for the portable `CURL_POPCOUNT64` and `CURL_CTZ64` helpers.
- Uses curl allocation helpers and debug assertions.

## Integration points
- Offers the sparse-memory counterpart to `uint-bset.c`; callers choose between them based on occupancy assumptions.
- The shared bit helper dependency keeps iteration and counting logic consistent with the dense bitset implementation.

## Risks
- The embedded-head optimization makes insertion logic less obvious than a plain sentinel list. Changes here risk corrupting list ordering or losing the first chunk.
- Empty chunks are not removed after `remove()`, so a workload with churn can accumulate structural overhead even if the logical set becomes sparse again.
- Iteration depends on sorted chunk offsets; any insertion-order bug would break `first()/next()` semantics.

## Test/build signals
- Debug builds check `CURL_UINT32_SPBSET_MAGIC`.
- Declares `uint32_spbset_clear` for `@unittest 3213`.
