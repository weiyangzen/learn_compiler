# Research: sources/cargo/src/cargo/ops/cargo_pkgid.rs

## Purpose
Implements the `cargo pkgid` operation, returning the canonical `PackageIdSpec` for either the current package or a user-supplied package query.

## Important APIs/Data Structures
- `pkgid` is the only public function.
- It works with `Workspace`, `PackageIdSpec`, and the `PackageIdSpecQuery` trait.

## Control Flow
The function loads the workspace lockfile through `ops::load_pkg_lockfile`. If there is no `Cargo.lock`, it fails immediately because package ID resolution depends on a concrete resolve graph. With a supplied `spec`, it queries the resolved package set; otherwise it returns the current workspace package ID converted to a spec.

## Dependencies
- Cargo core: `Workspace`, `PackageIdSpec`, `PackageIdSpecQuery`.
- Cargo ops: `load_pkg_lockfile`.

## Integration Points
- Provides a thin CLI/backend bridge for commands that need Cargo’s canonical package ID formatting.
- Depends on lockfile resolution rather than manifest-only lookup, so it aligns with actual selected dependency versions.

## Risks
- Behavior is intentionally unavailable without a lockfile, which can surprise callers expecting manifest-only package lookup.
- Query semantics are delegated entirely to `PackageIdSpec::query_str`, so ambiguity or matching edge cases are external to this file.

## Test/Build Signals
The main signal is lockfile presence. A valid `Cargo.lock` plus a resolvable spec yields a stable `PackageIdSpec`; missing lockfiles or ambiguous queries fail immediately.
