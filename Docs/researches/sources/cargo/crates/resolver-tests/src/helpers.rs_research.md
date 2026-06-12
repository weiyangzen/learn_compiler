# Research: sources/cargo/crates/resolver-tests/src/helpers.rs

## Purpose
Provides compact constructors, traits, macros, and assertions for building synthetic registries and dependency graphs in resolver tests.

## Important APIs/data structures
- Traits:
  - `ToDep` for converting strings or `Dependency` values into configured dependencies.
  - `ToPkgId` for converting package identifiers from strings, tuples, or `PackageId`.
- Macro `pkg!` for concise `Summary` construction.
- Constructors/utilities: `pkg`, `pkg_dep`, `pkg_dep_with`, `pkg_dep_link`, `pkg_id`, `pkg_id_source`, `pkg_loc`, `dep`, `dep_req`, `dep_req_kind`, `dep_req_platform`, `dep_loc`, `dep_kind`, `dep_platform`, `registry`, `names`, `loc_names`, `remove_dep`.
- Assertions: `assert_contains`, `assert_same`.

## Control flow
- String-based helpers consistently parse dependencies or package IDs against a lazily initialized example registry `SourceId`.
- `pkg_dep` and related helpers derive `links` automatically for names ending in `-sys`, mirroring Cargo's single-link semantics in tests.
- `remove_dep` clones a `Summary`, removes one dependency, and reconstructs the summary with minimal copied metadata.
- Assertion helpers emphasize set containment instead of order.

## Dependencies
- Cargo internals: `Dependency`, `PackageId`, `SourceId`, `Summary`, `GitReference`, `DepKind`, `IntoUrl`.
- Std: `BTreeMap`, `Debug`, `OnceLock`.

## Integration points
- Used pervasively by `src/lib.rs`, `tests/resolve.rs`, and `tests/pubgrub.rs`.
- The `pkg!` macro defines the ergonomic DSL visible throughout resolver tests.

## Risks
- Some reconstruction helpers intentionally omit less common `Summary` fields, noted in comments.
- Helpers hardcode example.com and master-branch git references, which is fine for tests but narrows modeled scenarios.
- Automatic `-sys` link inference can hide explicit-link edge cases unless callers use `pkg_dep_link`.

## Test/build signals
- No direct unit tests here, but nearly every resolver test depends on these helpers being correct.
