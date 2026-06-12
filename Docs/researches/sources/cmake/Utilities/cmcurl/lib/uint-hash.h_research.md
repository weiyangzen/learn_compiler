# Research: sources/cmake/Utilities/cmcurl/lib/uint-hash.h

## Purpose
Declares a fixed-slot hash table interface for `uint32_t` keys mapped to opaque pointer values.

## Important APIs/data structures
- `typedef void Curl_uint32_hash_dtor(uint32_t id, void *value);`: optional destructor callback for removed or replaced entries.
- `struct uint_hash`:
  - `table`: bucket array
  - `dtor`: cleanup callback
  - `slots`: configured bucket count
  - `size`: active entry count
  - debug init marker
- Main APIs:
  - `Curl_uint32_hash_init()`
  - `Curl_uint32_hash_destroy()`
  - `Curl_uint32_hash_set()`
  - `Curl_uint32_hash_remove()`
  - `Curl_uint32_hash_get()`
  - `Curl_uint32_hash_count()`
  - `Curl_uint32_hash_visit()`
- `Curl_uint32_hash_visit_cb()`: iteration callback with early-stop semantics.

## Control flow
The header specifies a straightforward lifecycle:
1. Initialize with a chosen slot count and optional destructor.
2. Insert/replace keyed values.
3. Query, remove, count, or visit entries.
4. Destroy to release entries and buckets.

No resizing API is exposed, so the table shape is fixed for its lifetime.

## Dependencies
- Includes `curl_setup.h`.
- Uses opaque `struct uint_hash_entry` as a private implementation detail.

## Integration points
- Implemented in `uint-hash.c`.
- Suitable for internal registries where keys are numeric IDs and the caller owns value semantics.

## Risks
- Because capacity is expressed as bucket count rather than max entries, users need to pick a reasonable slot count up front to avoid long chains.
- The destructor callback runs on overwrite and removal, so callers must not keep stale aliases to values without managing ownership explicitly.

## Test/build signals
- No tests in the header itself.
- The API shape signals deterministic, non-resizing behavior that should be covered by callers needing performance guarantees.
