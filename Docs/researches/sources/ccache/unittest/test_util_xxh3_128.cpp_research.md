# Research: sources/ccache/unittest/test_util_xxh3_128.cpp

## Purpose
This file checks deterministic behavior of the 128-bit XXH3 wrapper.

## Important APIs/data structures
- `util::XXH3_128`.
- `update(util::to_span(...))`, `digest()`, and `reset()`.
- `util::format_base16` over the 16-byte digest buffer.

## Control flow
The single test case asserts the digest for the initial state, after hashing `"foo"`, after an additional `"t"` update, and after reset. This verifies both incremental updates and reset semantics.

## Dependencies
It depends on `ccache/util/xxh3_128.hpp`, `ccache/util/string.hpp`, and doctest.

## Integration points
This wrapper is likely used in modern hash-based cache keys or internal fingerprints where a fast non-cryptographic 128-bit digest is sufficient.

## Risks
Golden digests are intentionally strict. Any upstream XXH3 wrapper change, initialization tweak, or byte-order handling change will fail the test immediately.

## Test/build signals
The `util::XXH3_128` suite provides a fast golden-vector check for the 128-bit hash wrapper.
