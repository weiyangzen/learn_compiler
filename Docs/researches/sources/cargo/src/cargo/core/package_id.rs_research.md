# Research: sources/cargo/src/cargo/core/package_id.rs

## Purpose
This module defines Cargo's canonical package identity: name + semantic version + source. It also implements global interning so repeated `PackageId` construction is cheap and pointer-comparable, while preserving separate notions of exact equality for cache storage versus user-facing/source-normalized equality.

## Important APIs/Data Structures
- `PackageId`: copyable handle to a leaked, interned `PackageIdInner`.
- `PackageIdInner`: exact identity payload with `InternedString`, `semver::Version`, and `SourceId`.
- `PACKAGE_ID_CACHE`: `OnceLock<Mutex<HashSet<&'static PackageIdInner>>>` that interns all package IDs process-wide.
- `PackageIdStableHash<'a>`: helper wrapper for reproducible hashing of path sources relative to a workspace path.
- Constructors and transformers: `try_new`, `new`, `with_source_id`, `map_source`, `to_spec`, `stable_hash`, `tarball_name`.

## Control Flow
- `try_new` parses a version string and forwards to `new`.
- `new` builds a temporary `PackageIdInner`, checks the global cache for an equal entry, and leaks/inserts a boxed value if missing.
- `PackageIdInner` uses `SourceId::full_eq`/`full_hash`; `PackageId` itself uses the looser `SourceId` equality/hash semantics. This preserves exact interning for build metadata and source precision while keeping externally visible equality aligned with Cargo resolution rules.
- Serde serialization emits `name version (url)`, and deserialization parses the same format back into a `PackageId`.
- `stable_hash` delegates path normalization to `SourceId::stable_hash` so absolute workspace paths do not destabilize symbol metadata.

## Dependencies
- Core types: `PackageIdSpec`, `SourceId`.
- Utilities: `InternedString`, `CargoResult`.
- External crates: `semver`, `serde`.
- Concurrency primitives: `Mutex`, `OnceLock`.

## Integration Points
- Used throughout Cargo as the primary node key for resolution graphs, lockfiles, package caches, and diagnostics.
- `to_spec` feeds higher-level package-id selection logic from `package_id_spec.rs`.
- Stable hashing participates in reproducible build behavior for path dependencies.

## Risks
- The cache intentionally leaks interned entries for process lifetime; that is acceptable for Cargo's workload but is still an unbounded cache.
- Equality is intentionally split between `PackageIdInner` and `PackageId`; callers that assume one exact notion everywhere can introduce subtle bugs.
- Serialization format is string-based and rigid; malformed or legacy variants fail during parsing.

## Test/Build Signals
- Inline unit tests verify invalid version strings fail cleanly in `try_new`.
- Debug and display impls expose source/version state, which is useful in resolver and lockfile diagnostics.
- Build-time correctness relies on hash/equality coherence between the custom impls.
