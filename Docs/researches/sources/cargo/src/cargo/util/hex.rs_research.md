# Research: sources/cargo/src/cargo/util/hex.rs

## Purpose
This module provides small hashing and hex-encoding helpers used for stable short identifiers inside Cargo.

## Important APIs/Data Structures
- `to_hex(num: u64) -> String` hex-encodes a `u64` in little-endian byte order.
- `hash_u64<H: Hash>(hashable)` computes a stable `u64` hash with `StableHasher`.
- `hash_u64_file(&File)` hashes file contents in chunks.
- `short_hash(&H)` is a convenience wrapper that returns a hex string.

## Control Flow
- `hash_u64` hashes the caller-supplied value directly into `StableHasher` and returns `Hasher::finish`.
- `hash_u64_file` repeatedly reads 64 KiB chunks until EOF and feeds them into the same stable hasher.
- `short_hash` simply composes `hash_u64` with `to_hex`.

## Dependencies
- Uses `super::StableHasher`, the `hex` crate, and standard `Read` / `Hash` traits.

## Integration Points
- `logger.rs` uses `short_hash` when constructing `RunId`.
- `rustc.rs` uses stable hashing for compiler and process fingerprints.

## Risks
- `hash_u64_file` reads from the file's current cursor position, so callers must seek appropriately if they need a full-file hash.
- `to_hex` encodes little-endian bytes, which is stable but not human-obvious if compared to plain integer formatting.
- The helper is for identity/fingerprint use, not security.

## Test/Build Signals
This file has no local unit tests. It is simple enough that downstream consumers primarily validate it through deterministic fingerprint behavior.
