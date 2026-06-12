# Research: sources/cmake/Utilities/cmcurl/lib/uint-table.c

## Purpose
Implements a direct-index table from `uint32_t` keys to opaque pointers, with fixed capacity, optional entry destructors, round-robin key allocation, and ordered iteration over occupied rows.

## Important APIs/data structures
- `struct uint32_tbl` from the header:
  - `rows`: array of `void *`
  - `entry_dtor`
  - `nrows`
  - `nentries`
  - `last_key_added`
  - debug init marker
- Public APIs:
  - `Curl_uint32_tbl_init()`
  - `Curl_uint32_tbl_resize()`
  - `Curl_uint32_tbl_destroy()`
  - `Curl_uint32_tbl_capacity()`
  - `Curl_uint32_tbl_count()`
  - `Curl_uint32_tbl_get()`
  - `Curl_uint32_tbl_add()`
  - `Curl_uint32_tbl_remove()`
  - `Curl_uint32_tbl_contains()`
  - `Curl_uint32_tbl_first()`
  - `Curl_uint32_tbl_next()`
- Internal helpers:
  - `uint32_tbl_clear_rows()`
  - `uint32_tbl_next_at()`
  - `uint32_tbl_clear()` exposed to unit tests

## Control flow
Initialization zeroes the structure, records the optional destructor, and sets `last_key_added` to `UINT32_MAX`. `Curl_uint32_tbl_resize()` allocates a new row array, copies overlapping entries, and if shrinking, destroys entries whose keys are now out of range.

`Curl_uint32_tbl_add()` only succeeds when there is free capacity. It chooses a key by scanning from `last_key_added + 1` to the end, then wraps around to zero, which spreads allocations rather than always reusing the lowest free key. The selected row stores the entry pointer, increments `nentries`, and updates `last_key_added`.

Removal delegates to `uint32_tbl_clear_rows()` for a single-row range, ensuring destructor handling is centralized. Ordered iteration scans rows linearly:
- `first()` starts at row 0.
- `next()` starts at `last_key + 1`.

## Dependencies
- Includes `curl_setup.h` and `uint-table.h`.
- Uses curl allocation helpers, `CURLMIN`, and debug assertions.

## Integration points
- Useful for ID-to-pointer registries where direct indexing is acceptable and dense integer keys are desired.
- Destructor callback allows callers to centralize entry cleanup within container operations.

## Risks
- `Curl_uint32_tbl_resize()` rejects zero capacity, so callers must preserve at least one row even when logically emptying the table.
- Round-robin `add()` avoids hot-spot reuse but means callers cannot assume the lowest free key is returned.
- Since keys are direct row indexes, very large sparse key spaces are memory-inefficient compared with `uint-hash` or `uint-spbset`.

## Test/build signals
- Debug builds validate `CURL_UINT32_TBL_MAGIC`.
- Declares `uint32_tbl_clear` for `@unittest 3212`.
