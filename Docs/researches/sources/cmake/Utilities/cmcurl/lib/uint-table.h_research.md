# Research: sources/cmake/Utilities/cmcurl/lib/uint-table.h

## Purpose
Declares a direct-index table for mapping bounded `uint32_t` keys to pointer entries, including automatic key assignment and ordered iteration.

## Important APIs/data structures
- `typedef void Curl_uint32_tbl_entry_dtor(uint32_t key, void *entry);`: optional per-entry cleanup hook.
- `struct uint32_tbl`:
  - `rows`
  - `entry_dtor`
  - `nrows`
  - `nentries`
  - `last_key_added`
  - debug init marker
- Lifecycle:
  - `Curl_uint32_tbl_init()`
  - `Curl_uint32_tbl_resize()`
  - `Curl_uint32_tbl_destroy()`
- Queries and mutation:
  - `Curl_uint32_tbl_capacity()`
  - `Curl_uint32_tbl_count()`
  - `Curl_uint32_tbl_get()`
  - `Curl_uint32_tbl_add()`
  - `Curl_uint32_tbl_remove()`
  - `Curl_uint32_tbl_contains()`
  - `Curl_uint32_tbl_first()`
  - `Curl_uint32_tbl_next()`

## Control flow
The header defines two usage modes:
- explicit key storage via `get/remove/contains`
- automatic key assignment via `add`, which promises round-robin allocation and never returns `UINT_MAX`

The iteration contract matches the same mutation-aware semantics used by the bitset headers, allowing traversal during incremental modification.

## Dependencies
- Includes `curl_setup.h`.
- Depends on the implementation to manage row-array allocation and destructor invocation.

## Integration points
- Implemented by `uint-table.c`.
- Provides a container alternative to `uint-hash.h` when direct indexing and stable bounded capacity are acceptable.

## Risks
- The comments specify that shrinking removes all entries at keys `>= nrows`; callers must expect destructor side effects during resize.
- Because `add()` chooses free rows automatically, callers that need externally chosen keys must manage placement outside this abstraction.

## Test/build signals
- No tests in the header itself.
- The interface comments define observable allocation and iteration behavior that higher-level tests can validate.
