# Research: sources/cargo/src/cargo/core/resolver/version_prefs.rs

## Purpose

This file implements version preference policy for dependency resolution. It does not resolve dependencies itself; instead, it ranks and sometimes filters candidate `Summary` values so the resolver in `mod.rs` explores versions in an order that reflects lockfile reuse, patch intent, MSRV compatibility, direct-minimal-version mode, and publish-time cutoffs.

## Important APIs and Data Structures

- `VersionPreferences`: mutable accumulator of preference inputs.
- `VersionOrdering`: global fallback ordering mode, either `MaximumVersionsFirst` or `MinimumVersionsFirst`.
- Preference setters:
  - `prefer_package_id`
  - `prefer_dependency`
  - `version_ordering`
  - `rust_versions`
  - `publish_time`
- `sort_summaries(&self, summaries: &mut Vec<Summary>, first_version: Option<VersionOrdering>)`: the central ranking/filtering API.

## Control Flow

Callers build a `VersionPreferences` instance incrementally, then pass candidate summaries into `sort_summaries`.

`sort_summaries` applies logic in a fixed order:

1. Determine whether each package is preferred either by exact `PackageId` match or by matching one of the stored preferred patch dependencies.
2. If `publish_time` is set, remove summaries whose `Summary::pubtime()` exceeds that cutoff.
3. Sort by:
   - preferred package status first,
   - then MSRV compatibility count if `rust_versions` were supplied,
   - then semantic version order according to `first_version` if provided, otherwise the stored `version_ordering`.
4. If `first_version` is `Some`, truncate the vector to the single best candidate after sorting.

`msrv_compat_count` implements the second sort key. Packages without a declared Rust version are treated as compatible with all configured Rust-version caps; packages with a declared `rust-version` are scored by how many configured versions they satisfy.

## Dependencies

- Uses `Dependency`, `PackageId`, and `Summary` from Cargo core.
- Depends on `InternedString` names inside stored patch-preference maps.
- Uses `PartialVersion` for configured Rust-version limits.
- Consumes `Summary::pubtime()` and `Summary::rust_version()` from `core/summary.rs`.
- Uses `jiff::Timestamp` for publish-time filtering.

## Integration Points

- `resolver/mod.rs` passes `VersionPreferences` into `RegistryQueryer`, making this file part of candidate-order control rather than graph validation.
- `first_version` lets direct dependencies be forced into one-candidate exploration modes such as minimal-versions, while transitive dependencies continue using normal ordering.
- Preference by `Dependency` matches `[patch]`-style intent by testing whether a preferred dependency spec matches each candidate `PackageId`.

## Risks

- This logic changes search order, so it can affect both performance and which successful resolution Cargo finds first.
- The `first_version` truncation step intentionally discards all but one candidate after sorting; callers must only use it in contexts where that pruning is semantically acceptable.
- MSRV ranking is count-based, not a strict pass/fail tier by one selected toolchain, so behavior may surprise maintainers expecting a single-version check.
- Packages without `rust-version` metadata are treated as maximally compatible, which biases selection toward legacy crates when MSRV data is sparse.

## Test/Build Signals

- The file contains a focused `#[cfg(test)]` module covering:
  - exact package preference,
  - dependency-spec preference,
  - combined preferences,
  - single and multiple Rust-version compatibility ordering,
  - empty candidate vectors.
- Tests construct real `Summary` objects via `Summary::new`, which also indirectly exercises the summary contract used by the resolver.
