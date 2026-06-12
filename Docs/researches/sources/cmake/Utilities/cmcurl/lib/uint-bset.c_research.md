# Research: sources/cmake/Utilities/cmcurl/lib/uint-bset.c

## Purpose
Implements a dense bitset for `uint32_t` values with efficient add/remove/contains operations and ordered iteration. It is optimized for sets that may be relatively full within a bounded numeric capacity.

## Important APIs/data structures
- `struct uint32_bset` from the header stores:
  - `uint64_t *slots`
  - `nslots`
  - `first_slot_used` as a scan accelerator
  - debug magic in `DEBUGBUILD`
- Lifecycle:
  - `Curl_uint32_bset_init()`
  - `Curl_uint32_bset_resize()`
  - `Curl_uint32_bset_destroy()`
- Query/mutation:
  - `Curl_uint32_bset_count()`
  - `Curl_uint32_bset_empty()`
  - `Curl_uint32_bset_clear()`
  - `Curl_uint32_bset_add()`
  - `Curl_uint32_bset_remove()`
  - `Curl_uint32_bset_contains()`
  - `Curl_uint32_bset_first()`
  - `Curl_uint32_bset_next()`
- Bit primitives:
  - `Curl_popcount64()`
  - `Curl_ctz64()`
  - exported only when fallback implementations are needed

## Control flow
Initialization zeroes the structure and stamps a debug magic number. Resizing rounds capacity up to 64-bit slot boundaries, allocates a new slot array, copies overlapping bits, and resets `first_slot_used`. Mutation routines map each integer to `slot = i / 64` and `bit = i % 64`.

Iteration is intentionally ordered:
- `Curl_uint32_bset_first()` scans from `first_slot_used`, finds the least-significant set bit in the first non-zero slot via `CURL_CTZ64`, returns that value, and updates the accelerator.
- `Curl_uint32_bset_next()` increments `last`, searches within the current slot first using bit shifting, then scans subsequent slots.

The fallback bit helpers implement portable popcount and count-trailing-zero operations without compiler intrinsics.

## Dependencies
- Includes `curl_setup.h` and its own header.
- Uses curl allocation helpers and macros like `CURLMIN`.
- Unit-test exposure depends on the `UNITTEST` macro environment.

## Integration points
- `uint-spbset.c` reuses the fallback bit primitives declared in `uint-bset.h`.
- Any curl subsystem needing a compact bounded integer set can build on this implementation.

## Risks
- `first_slot_used` is a performance hint, not a full invariant. Incorrect maintenance would not necessarily corrupt membership but could degrade scans or miss elements if set inconsistently.
- Capacity is bounded by the allocated slot array; callers must resize before adding larger values.
- `Curl_uint32_bset_clear()` sets `first_slot_used` to `UINT32_MAX`, which is relied on by later scans as an empty-set sentinel.

## Test/build signals
- Declares local unit-test entry points:
  - `uint32_bset_capacity` annotated with `@unittest 3211`
- Debug builds validate initialization state with a magic constant.
