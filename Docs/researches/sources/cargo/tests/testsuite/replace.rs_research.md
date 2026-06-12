# Research: sources/cargo/tests/testsuite/replace.rs

## Purpose
This file is the regression suite for Cargo's deprecated-but-still-supported `[replace]` mechanism. It verifies valid replacement of registry packages with git or path sources, propagation through transitive graphs and lockfiles, ambiguous or malformed replacement specifications, interactions with feature settings, metadata matching, workspaces, and cycle/error handling.

## Important APIs/data structures
- `Package` publishes base registry crates, while `git::repo(...)` and local `project()` trees supply replacement sources.
- The manifest snippets under test revolve around `[replace]` entries keyed by package ID specs such as `"bar:0.1.0"` or fully qualified registry URLs.
- `basic_manifest()` is used for quick replacement source creation where only the package name/version must line up with the replacement spec.
- Assertions rely heavily on exact stderr snapshots because `[replace]` affects resolution, update behavior, ambiguity diagnostics, and warnings about unused or malformed replacement fields.

## Control flow
- The opening tests cover the happy path and manifest-shape validation: simple replacement works, `features` and `default-features` inside `[replace]` are ignored with warnings, and malformed specs like missing versions or semver requirements are rejected during manifest parsing.
- The next group exercises resolution semantics: replacing a transitive dependency, ensuring the replacement persists across rebuilds, using path replacements, selecting only one version with a spec, and letting a replacement add its own dependencies.
- Several tests then codify negative or ambiguous cases: lockfile stability, wrong package name, replacement source missing a manifest, overlapping replacement specs, `cargo test -p` ambiguity between registry and replacement source, and update behavior with generated lockfiles.
- Later tests get more structural: replacement should not recursively override itself, multiple replacements can coexist in a lockfile (`override_an_override()`), unused replacements should warn only when actually unused, workspace members should not receive spurious warnings if another member uses the replacement, and path replacements can bring their own path dependencies.
- The final block covers subtle version/spec rules: default-feature interactions, cycles introduced by a replacement depending back on the root, semver metadata matching, replacement specs that include or omit build metadata, and warnings versus hard errors when metadata prevents a match.

## Dependencies
- Internal harness dependency: `crate::prelude::*`.
- Test support: `git`, `paths`, `registry::Package`, `basic_manifest`, `project`, and `str`.
- The file depends on Cargo's package ID specification parser, resolver, lockfile reader/writer, workspace logic, and diagnostics layer much more than on raw compilation behavior.

## Integration points
- Exercises manifest parsing for `[replace]`, including field validation and spec normalization.
- Exercises resolver behavior when a replacement swaps in a different source while preserving package identity.
- Exercises lockfile and `cargo update` integration, including cases where both original and replaced identities remain visible and ambiguous.
- Exercises workspace scoping and warning emission, ensuring unused replacement warnings are attached to actual graph usage.
- Exercises semver/build-metadata matching rules at the package-ID-spec layer, which is easy to break if replacement lookup becomes too generic.

## Risks
- `[replace]` is legacy functionality with many edge cases and low day-to-day visibility, which makes it a likely regression surface during resolver or manifest cleanup work.
- A large fraction of the file pins exact diagnostics. Small changes in ambiguity wording, warning formatting, or update summaries will cause churn.
- Several tests rely on the distinction between replacement identity and dependency feature configuration; edits that accidentally treat `[replace]` like `[dependencies]` could create subtle breakage.
- The semver metadata cases show a non-obvious hazard: a generic-looking replacement spec can accidentally match an unrelated build-metadata variant. That behavior is easy to disturb if matching logic is simplified.

## Test/build signals
- Success signals include successful `check`, `run`, `generate-lockfile`, and repeated rebuilds when replacements are valid and stable.
- Failure signals cover manifest parse errors, missing manifests in replacement sources, unused replacement warnings, ambiguous package specifications, overlapping replacement specs, dependency cycles, and metadata mismatch errors.
- Rebuild-stability signals are the repeated no-op `check` runs after a replacement is already resolved, proving Cargo does not continually churn the graph.
