# Research: sources/cargo/src/cargo/util/toml_mut/upgrade.rs

## Purpose
This module upgrades an existing semver requirement string to match a newer concrete version while preserving as much of the user's original operator style as possible. It is a focused helper for manifest-editing workflows and is explicitly noted as copied from `cargo-edit`.

## Important APIs/Data Structures
- `upgrade_requirement(req, version) -> CargoResult<Option<(String, semver::VersionReq)>>`: main entrypoint returning either no change or an updated textual requirement plus parsed requirement.
- `set_comparator(...)`: rewrites one semver comparator according to operator-specific rules.
- `matches_greater(...)`: helper used to avoid downgrading or regressing pre-release requirements.
- `assign_partial_req(...)`: copies version components into exact/caret/tilde comparators while preserving required precision.
- `unsupported_version_req(...)`: constructs the error for unsupported comparator forms.

## Control Flow
`upgrade_requirement` parses the incoming requirement string into a `semver::VersionReq`. Empty comparator lists are treated as "matches everything" and return `None`. Otherwise each comparator is filtered and mapped: prerelease comparators are only upgraded when the new version is actually greater, then `set_comparator` updates the comparator based on its operator. Wildcards copy the visible major/minor/patch precision, while exact, tilde, and caret comparators use `assign_partial_req`.

Unsupported ordering comparators such as `>`, `>=`, `<`, and `<=` are rejected, because the helper is designed for version bumps rather than arbitrary constraint rewriting. After reconstructing the new requirement, the function strips a generated leading `^` if the original textual form omitted it, validates in debug builds that the new requirement matches the target version, and returns `None` if the resulting text is unchanged.

## Dependencies
- `semver` for `Version`, `VersionReq`, `Comparator`, and operator enums.
- Cargo's `CargoResult` plus `anyhow::format_err!` through `unsupported_version_req`.
- Standard formatting via `Display`.

## Integration Points
- Used by mutable dependency-editing flows that need to bump version constraints without replacing the whole dependency declaration.
- Keeps Cargo's editing behavior aligned with `cargo-edit` semantics, which reduces surprises for users moving between tools.
- Returns both text and parsed requirement so callers can update TOML while still performing semantic checks if needed.

## Risks
- Semver requirement rewriting is user-visible and subtle; preserving shorthand forms like implicit caret requirements is important for minimizing manifest churn.
- Unsupported comparator rejection is intentional, but callers must handle those errors cleanly or upgrades will fail on advanced version syntax.
- The prerelease guard is narrow and tied to specific Cargo issues mentioned in comments; future semver edge cases could require revisiting the filtering logic.

## Test/Build Signals
- This file contains an inline `#[cfg(test)]` suite covering wildcard, caret, tilde, exact, and prerelease upgrade behavior.
- The debug assertion that the reconstructed requirement matches the target version is a strong internal invariant check during development builds.
- The absence of broader integration code here keeps the module small and easily testable in isolation.
