# Research: sources/ccache/unittest/test_hash.cpp

## Purpose
This file checks deterministic behavior of the core `Hash` wrapper using known digests and state-management invariants.

## Important APIs/data structures
- `Hash().hash(...).digest()`.
- `Hash::Digest` formatting through `util::format_base16`.
- Incremental update behavior across multiple `hash()` calls.

## Control flow
The suite first verifies known digests for the initial state, the empty string, a short string, a phrase, and a longer fixture. It then checks two stateful properties: calling `digest()` must not disturb later incremental hashing, and calling `digest()` multiple times must be idempotent.

## Dependencies
The tests include `ccache/hash.hpp`, `ccache/util/string.hpp`, and doctest.

## Integration points
`Hash` underlies cache keys, manifest keys, and auxiliary hashing utilities. The suite acts as a golden-vector check for the chosen digest implementation and its wrapper semantics.

## Risks
Golden hashes are intentionally brittle: any algorithm swap or initialization change will fail immediately. The suite does not cover binary input ranges or thread safety.

## Test/build signals
The `Hash` suite is a foundational signal that digest generation and incremental state handling remain stable.
