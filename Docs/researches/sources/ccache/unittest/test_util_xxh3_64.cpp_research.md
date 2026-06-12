# Research: sources/ccache/unittest/test_util_xxh3_64.cpp

## Purpose
This file checks deterministic behavior of the 64-bit XXH3 wrapper.

## Important APIs/data structures
- `util::XXH3_64`.
- `update(const void*, size)`.
- `digest()` and `reset()`.

## Control flow
A single test verifies the initial digest, the digest after hashing `foo`, after one more byte update, and after reset. The sequence confirms incremental state accumulation and reset behavior.

## Dependencies
It depends on `ccache/util/xxh3_64.hpp` and doctest.

## Integration points
Like the 128-bit variant, this wrapper is a building block for fast fingerprinting and checksum tasks inside ccache.

## Risks
The suite is golden-value based and will fail on any intentional or accidental algorithm-wrapper change.

## Test/build signals
The `util::XXH3_64` suite is a minimal but strong signal that the 64-bit wrapper still produces the expected digests.
