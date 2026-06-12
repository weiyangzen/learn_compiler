# Research: sources/cargo/src/cargo/ops/cargo_read_manifest.rs

## Purpose
Loads a package manifest from disk and ensures the caller gets a real package, not a virtual workspace manifest.

## Important APIs/Data Structures
- `read_package` is the single public entry point.
- Uses `EitherManifest` to distinguish real package manifests from virtual manifests before constructing `Package`.

## Control Flow
The function traces the request, calls `util::toml::read_manifest`, pattern-matches on the returned `EitherManifest`, and either builds `Package::new` or errors if the manifest is virtual. The error message explicitly points out that a package manifest was expected.

## Dependencies
- Cargo core: `EitherManifest`, `Package`, `SourceId`.
- Cargo utilities: `read_manifest`, `GlobalContext`, tracing.

## Integration Points
- Acts as a normalization boundary for callers that need a `Package` object and do not want to handle virtual-manifest branching themselves.

## Risks
- The only meaningful branch is virtual-vs-real manifest handling, so callers that actually wanted workspace-level behavior must not route through this helper.

## Test/Build Signals
Successful parsing and `EitherManifest::Real` conversion are the only positive signals. Virtual manifests are treated as a hard error rather than a soft fallback.
