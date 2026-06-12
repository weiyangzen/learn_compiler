# Research: sources/cargo/src/cargo/util/hasher.rs

## Purpose
This file is a very small compatibility layer that defines Cargo's stable non-cryptographic hashing primitive for utility code.

## Important APIs/Data Structures
- `StableHasher` is a public re-export of `rustc_stable_hash::StableSipHasher128`.

## Control Flow
There is no runtime logic here. The file exists so other modules can depend on a single Cargo-owned name for stable hashing instead of importing the upstream crate directly.

## Dependencies
- Depends entirely on `rustc_stable_hash`.

## Integration Points
- Re-exported from `util/mod.rs`.
- Consumed by `hex.rs` for short hashes and by `rustc.rs` for cache fingerprints.

## Risks
- The stability promise here is only as strong as Cargo's choice of upstream stable hasher type.
- The header comment explicitly says it is not suitable for cryptographic use.

## Test/Build Signals
This file has no local tests. Its main signal is that it compiles and remains type-compatible with downstream hashing code.
