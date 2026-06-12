# Research: sources/cargo/src/cargo/util/semver_eval_ext.rs

## Purpose
This file implements Cargo-specific pre-release matching semantics for `semver::VersionReq`, extending the upstream crate's default behavior to support RFC 3493 style precise pre-release handling.

## Important APIs/Data Structures
- `matches_prerelease(req, ver)` is the entry point.
- Helper functions such as `matches_exact`, `matches_greater`, `matches_less`, `matches_exact_prerelease`, `matches_tilde_prerelease`, and `matches_caret_prerelease` implement comparator-specific behavior.
- `fill_partial_req` and `fill_partial_req_include_pre` normalize partial comparators into explicit lower/upper bounds.

## Control Flow
- `matches_prerelease` first detects whether any lower-bound comparator itself references a prerelease.
- It then evaluates every comparator with `matches_prerelease_impl`, dispatching by `Op`.
- For comparator forms without explicit prerelease tags, the helpers synthesize upper bounds such as `< next-version-0` to include or exclude prereleases correctly.
- Exact, tilde, and caret logic each rewrite partial ranges carefully to approximate Cargo's intended semantics on top of the upstream semver crate.

## Dependencies
- Uses only `semver::{Comparator, Op, Prerelease, Version, VersionReq}`.

## Integration Points
- `semver_ext.rs` exposes this functionality through `VersionReqExt::matches_prerelease` and `OptVersionReq::matches_prerelease`.

## Risks
- The behavior is subtle and policy-heavy; comments and tests note unresolved semantic questions around some upper-bound prerelease cases.
- This code intentionally reimplements parts of semver matching logic, so drift from upstream behavior is a maintenance risk.

## Test/Build Signals
This file has an extensive local test suite covering exact, greater/less, tilde, caret, partial requirements, and prerelease-edge semantics.
