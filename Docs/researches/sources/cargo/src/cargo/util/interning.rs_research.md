# Research: sources/cargo/src/cargo/util/interning.rs

## Purpose
This module provides a global string interner for frequently repeated string values in Cargo, trading bounded lookup overhead and intentional memory leaks for pointer-stable `'static` string storage.

## Important APIs/Data Structures
- `INTERNED_DEFAULT` seeds the global cache with `"default"`.
- `InternedString { inner: &'static str }` is the public wrapper and supports conversions from `&str`, `String`, and `Cow<str>`.
- `interned_storage()` returns the global `Mutex<HashSet<&'static str>>`.
- The type implements `Deref<Target=str>`, `Borrow<str>`, `Hash`, ordering, and Serde serialization/deserialization.

## Control Flow
- `InternedString::from(Cow<str>)` locks the global set, reuses an existing `'static` string if present, or leaks a new owned string into the process lifetime and inserts it into the set.
- Equality is pointer-based (`ptr::eq`) because successful interning guarantees identical content shares the same backing allocation.
- Hashing deliberately uses string contents, not pointer identity, so on-disk fingerprints stay stable across Cargo runs.

## Dependencies
- Uses `OnceLock<Mutex<_>>`, `HashSet`, `Cow`, and Serde.
- Deserialization uses `serde_untagged::UntaggedEnumVisitor`.

## Integration Points
- `rustc.rs` uses `InternedString` for the host triple.
- `sqlite.rs` teaches `rusqlite` how to persist `InternedString`.
- Any other utility layer wanting cheap clones and shared string storage can depend on this type.

## Risks
- New interned strings are intentionally leaked and never freed.
- The global mutex can become a contention point if many threads intern new strings frequently.
- Pointer-based equality is only correct if all instances come through the interner.

## Test/Build Signals
This file has no local tests. Its correctness depends on the invariants preserved by the conversion impls and the stable hash-by-content implementation.
