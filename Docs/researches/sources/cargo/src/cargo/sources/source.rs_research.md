# Research: sources/cargo/src/cargo/sources/source.rs

## Purpose
This file defines Cargo’s top-level `Source` abstraction for package providers. It standardizes how the resolver queries metadata, how packages are downloaded, how source freshness is fingerprinted, and how source instances are stored and forwarded.

## Important APIs/Data Structures
- `Source` trait defines `query`, `download`, `finish_download`, `fingerprint`, `describe`, `verify`, yank-related methods, and metadata helpers like `supports_checksums`.
- `QueryKind` captures different query semantics: `Exact`, `RejectedVersions`, `AlternativeNames`, and `Normalized`.
- `MaybePackage` distinguishes already-available packages from pending downloads with URL, descriptor, and optional authorization.
- Blanket `impl Source for &mut T` forwards trait calls through mutable references.
- `SourceMap<'src>` is a `SourceId -> Rc<dyn Source>` registry used to store instantiated sources.

## Control Flow
- `query_vec` is the only built-in combinator: it collects callback-based `query` results into a `Vec<IndexSummary>`.
- Default trait methods keep behavior minimal: `replaced_source_id` falls back to `source_id`, `verify` is a no-op, and `is_replaced` is false.
- The forwarding impl allows callers to pass `&mut` sources without reboxing or special casing.
- `SourceMap` centralizes insertion by deriving keys from `source.source_id()`, iteration, and merging from another map without overwriting existing entries.

## Dependencies
- Depends on Cargo core types `SourceId`, `Dependency`, `Package`, and `PackageId`.
- Uses `IndexSummary` from the sources layer and `CargoResult` for all fallible operations.
- Uses `Rc` for shared ownership of source trait objects inside `SourceMap`.

## Integration Points
- Every concrete source implementation in Cargo, including registries, git, path, and replacement sources, implements this trait.
- Resolver and downloader code depend on `QueryKind` and `MaybePackage` behavior defined here.
- `SourceMap` is the common storage mechanism for multiple instantiated sources.

## Risks
- Trait changes here ripple across all Cargo source implementations.
- The callback-based `query` API makes ordering and streaming behavior part of the contract even though it is not encoded in the type system.
- `SourceMap::insert` silently replaces existing entries with the same `SourceId`.

## Test/Build Signals
- Compile-time breakage is immediate if the trait contract changes because many source implementations must update in lockstep.
- Behavior-level tests should focus on consistent query/download semantics across different concrete sources.
- `QueryKind` additions or semantic changes have resolver-wide impact.
