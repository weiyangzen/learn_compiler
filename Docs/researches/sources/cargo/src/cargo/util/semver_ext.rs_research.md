# Research: sources/cargo/src/cargo/util/semver_ext.rs

## Purpose
This module layers ergonomic Cargo-focused helpers on top of `semver::Version` and `VersionReq`, including an extended optional/locked/precise requirement type.

## Important APIs/Data Structures
- `VersionExt` adds `is_prerelease`, `to_req`, `to_exact_req`, and `to_caret_req` to `Version`.
- `VersionReqExt` adds `matches_prerelease`.
- `OptVersionReq` models `Any`, plain `Req`, `Locked(version, req)`, and `Precise(version, req)`.

## Control Flow
- `VersionExt::to_req` constructs a one-comparator `VersionReq` from a concrete version and operator.
- `OptVersionReq::lock_to` converts a matching requirement into a reproducibility-focused exact lock.
- `precise_to` records a version for `cargo update --precise` semantics without collapsing the original request meaning.
- `matches_prerelease` delegates to `semver_eval_ext` only for the plain `Req` variant; locked and precise requirements use `matches`.
- `matches` treats `Locked` as exact full-version equality including build metadata, while `Precise` allows metadata flexibility if the precise version did not itself specify metadata.

## Dependencies
- Uses `semver`, `std::fmt`, and the local `semver_eval_ext` helper module.

## Integration Points
- Re-exported from `util/mod.rs` as part of Cargo's common semver utility surface.
- Likely used in dependency resolution and `cargo update` flows where locked versus precise semantics matter.

## Risks
- The distinction between `Locked` and `Precise` is subtle but behaviorally important.
- Metadata-handling policy is intentionally Cargo-specific and differs from naïve semver equality assumptions.

## Test/Build Signals
This file has local tests around prerelease matching behavior and the `OptVersionReq` variants.
