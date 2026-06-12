# Research: sources/cargo/src/cargo/core/package_id_spec.rs

## Purpose
This module adds query/matching behavior on top of `PackageIdSpec`. It turns parsed package-id selectors into concrete `PackageId` lookups with ambiguity handling, suggestions, and matching against partial versions, URLs, and source kinds.

## Important APIs/Data Structures
- `PackageIdSpecQuery` trait:
  - `query_str`: parse + query in one step.
  - `matches`: test a single `PackageId`.
  - `query`: find exactly one matching `PackageId` or return an error.
- Internal `minimize` helper inside `query`: prints the shortest useful disambiguating specs for ambiguous matches.

## Control Flow
- `query_str` eagerly collects candidates, parses the spec, and adds edit-distance help if parsing fails.
- `matches` checks fields in order: name, optional partial version, optional URL, optional source kind.
- `query` filters all package IDs through `matches`.
- Zero matches trigger layered recovery:
  - retry without URL if the original spec had one;
  - retry without version if needed;
  - otherwise fall back to closest package-name suggestions.
- Multiple matches build an ambiguity error and print narrowed specs, preferring `name@version` when version alone disambiguates and falling back to full `PackageIdSpec` otherwise.

## Dependencies
- Core types: `PackageId`, `PackageIdSpec`.
- Utility support: `edit_distance`, `CargoResult`.
- Error handling: `anyhow::{Context, bail}`.
- Standard collections: `HashMap`.

## Integration Points
- Used by commands that accept package selectors, especially profile overrides and user CLI targeting.
- Relies on `PackageId::to_spec` from `package_id.rs` for full disambiguation rendering.
- Supports version/source-sensitive workflows without exposing raw resolver internals.

## Risks
- Ambiguity handling assumes the available package list is the correct comparison universe; if callers pass partial lists, suggestions can mislead.
- Matching semantics around prerelease/build metadata come from `PackageIdSpec` partial-version behavior and can surprise users if they expect semver shorthand to include prereleases.
- The trait is implemented only for `PackageIdSpec`, so misuse with unparsed strings must go through `query_str`.

## Test/Build Signals
- Inline tests cover name-only matching, exact and partial versions, URL/kind matching, build metadata handling, and prerelease behavior.
- Error paths are designed to emit actionable `help:` text rather than raw parse failures.
