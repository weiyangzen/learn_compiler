# Research: sources/cmake/Utilities/cmcurl/lib/uint-bset.h

## Purpose
Defines the dense `uint32_t` bitset interface used for bounded integer membership sets and ordered iteration.

## Important APIs/data structures
- `struct uint32_bset`:
  - `slots`: array of 64-bit bit buckets
  - `nslots`: number of buckets
  - `first_slot_used`: cached lower bound for fast scans
  - optional debug init marker
- Lifecycle APIs:
  - `Curl_uint32_bset_init()`
  - `Curl_uint32_bset_resize()`
  - `Curl_uint32_bset_destroy()`
- Set operations:
  - `Curl_uint32_bset_count()`
  - `Curl_uint32_bset_empty()`
  - `Curl_uint32_bset_clear()`
  - `Curl_uint32_bset_add()`
  - `Curl_uint32_bset_remove()`
  - `Curl_uint32_bset_contains()`
  - `Curl_uint32_bset_first()`
  - `Curl_uint32_bset_next()`
- Portability macros for bit operations:
  - `CURL_POPCOUNT64`
  - `CURL_CTZ64`
  - with fallback function declarations when the platform does not provide equivalents

## Control flow
The header defines a capacity-then-use model:
- Caller initializes the structure.
- Caller resizes to support values in a chosen range.
- Caller performs mutation and ordered iteration using first/next.

The iteration contract explicitly allows modification during traversal, with documented behavior for additions and removals relative to the last visited value.

## Dependencies
- Includes `curl_setup.h`.
- Depends on standard fixed-width integer types and curl memory/config macros.

## Integration points
- Implemented by `uint-bset.c`.
- Fallback bit helpers are reused by `uint-spbset.c`.
- Alternative set representation `uint-spbset.h` is referenced in the comments as the sparse-memory tradeoff.

## Risks
- The comments note that the set only covers `0 .. nmax-1` rounded to a 64-value boundary. Misunderstanding that contract can cause silent `FALSE` returns from `add`.
- Iteration guarantees are subtle and intended to permit mutation during traversal; callers must not assume snapshot semantics.

## Test/build signals
- No tests in the header itself.
- Presence of fallback macro declarations signals portability-sensitive behavior that benefits from platform coverage.
