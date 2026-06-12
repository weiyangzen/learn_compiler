# Research: sources/cargo/src/cargo/core/summary.rs

## Purpose

This file defines `Summary`, Cargo's compact immutable package metadata object used during resolution, and the feature-map validation logic that turns raw manifest feature declarations into normalized `FeatureValue` structures. It is a key contract boundary between manifest parsing/index data and the resolver.

## Important APIs and Data Structures

- `Summary`: cheap-to-clone wrapper around `Arc<Inner>`.
- `Inner`: stores `package_id`, `dependencies`, `features`, optional `checksum`, optional `links`, optional `rust_version`, and optional `pubtime`.
- `Summary::new`: validates dependency/feature invariants and constructs the immutable summary.
- Mutation-style APIs that preserve structural sharing:
  - `override_id`
  - `set_checksum`
  - `set_pubtime`
  - `map_dependencies`
  - `try_map_dependencies`
  - `map_source`
- `MissingDependencyError`: detailed validation error for `dep?/feature` references whose dependency is absent.
- `FeatureValue`: normalized feature graph edge with variants `Feature`, `Dep`, and `DepFeature { weak }`.
- `FeatureMap = BTreeMap<InternedString, Vec<FeatureValue>>`.

## Control Flow

`Summary::new` is the entry point. It first rejects optional non-transitive dependencies, enforcing Cargo's rule that dev-dependencies cannot be optional in this context. It then calls `build_feature_map`, and if validation succeeds, stores the normalized result in an `Arc`.

`build_feature_map` performs the main transformation and validation pipeline:

1. Build `dep_map`, mapping each dependency name to whether any dependency with that name is optional.
2. Convert raw feature strings into `FeatureValue` instances via `FeatureValue::new`.
3. Add implicit features for optional dependencies that were not explicitly listed or hidden by `dep:` syntax.
4. Validate every feature edge:
   - feature-to-feature references must target another feature or a dependency name,
   - `dep:foo` must reference an optional dependency,
   - `foo/bar` and `foo?/bar` must reference an existing dependency,
   - `?` is only legal for optional dependencies,
   - `dep:` cannot be combined with `/`,
   - multiple slashes are rejected early.
5. Verify that every optional dependency is reachable from at least one feature entry.

If any rule fails, the function emits detailed `bail!` diagnostics, including a specialized `MissingDependencyError` in one branch.

`FeatureValue::new` is the normalization parser:

- strings containing `/` become `DepFeature`, with trailing `?` on the dependency side mapped to `weak = true`,
- strings with `dep:` prefix become `Dep`,
- all other strings become plain `Feature`.

## Dependencies

- Uses `Dependency`, `PackageId`, and `SourceId` from Cargo core.
- Depends on `InternedString`, `CargoResult`, and `closest_msg` utilities.
- Uses `FeatureName` and `RustVersion` from `cargo_util_schemas`.
- Uses `semver::Version`, `jiff::Timestamp`, and standard map/set types.

## Integration Points

- `resolver/features.rs` consumes `Summary::features()` and relies on the invariant that this file has already validated feature syntax and dependency references.
- `resolver/version_prefs.rs` uses `Summary::rust_version()` and `Summary::pubtime()` for MSRV and publish-time ordering.
- `resolver/resolve.rs` stores and exposes `Summary` objects for every resolved package.
- `map_source` and dependency-mapping helpers support source replacement workflows without reparsing manifests.

## Risks

- This file is a validation choke point; loosening or tightening rules changes both manifest acceptance and downstream resolver assumptions.
- Implicit feature insertion for optional dependencies interacts subtly with explicit `dep:` hiding semantics; regressions here would affect feature activation across the resolver.
- `Summary` equality and hashing only use `PackageId`, so two summaries with the same package identity but differing metadata are treated as equal.
- Several diagnostics depend on matching dependency names after TOML renaming and optionality collapsing, which can be easy to disturb with upstream data-model changes.

## Test/Build Signals

- There is no local `#[cfg(test)]` module in this file, but the implementation contains extensive user-facing validation errors and comments warning maintainers to coordinate schema/cache changes with index and summary cache formats.
- A compile-time check asserts `Summary: Sync`, signaling that this type is expected to be safely shareable across threads despite interior `Arc` usage.
