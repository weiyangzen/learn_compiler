# Research: sources/cargo/crates/resolver-tests/tests/validated.rs

## Purpose
Holds regression-style tests for Cargo's resolver validation layer. The file checks that `resolve_and_validated` accepts valid SAT resolutions and rejects cases where feature wiring, weak dependencies, renamed edges, target-specific dependencies, or version/channel interactions are inconsistent.

## Important APIs/Data Structures
Uses `registry(...)` to build an in-memory package index, `pkg!` and helper constructors like `dep_req`, `dep_kind`, `dep_platform`, and `pkg_dep_with` to describe packages, and `SatResolver::new(&reg)` as the concrete solver under test. `DepKind` from Cargo core is important because several tests distinguish normal, build, and development dependencies.

## Control Flow
Each `#[test]` constructs a miniature registry graph, creates a SAT resolver, and then calls either `resolve_and_validated(...)`, plain `resolve(...)`, or `sat_resolve(...)`. Assertions compare success and failure paths to document which cases are supported by validation versus only by the raw SAT search.

## Dependencies
Depends on `cargo::core::{Dependency, DepKind}` and the `resolver_tests` helper module/macros. The file is fully test-oriented and does not expose production APIs.

## Integration Points
Exercises the contract between registry fixture builders, the SAT resolver, and the post-resolution validation pass. Several tests encode historical bugs and unsupported weak-dependency cases, so this file acts as an executable compatibility spec for resolver behavior.

## Risks
The tests intentionally encode current limitations such as weak-dependency support gaps; if the underlying resolver changes, these assertions may start failing for either good or bad reasons. Because many fixtures are compact and synthetic, failures can point to broad resolver regressions without immediately revealing the production scenario that changed.

## Test/Build Signals
This file is pure test input. The strongest signals are the explicit `is_ok()` and `is_err()` assertions covering off-by-one bugs, conflict storage, missing features, shadowed renamed features, optional feature interactions, and default-feature handling across multiple major versions.
