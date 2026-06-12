# Research: sources/cargo/src/cargo/core/features.rs

## Purpose
This file is Cargo’s feature-gating and unstable-option policy hub. It tracks manifest `cargo-features`, Cargo edition state, and `-Z` unstable CLI flags, and it is the place where Cargo decides whether unstable syntax or behavior is permitted, stabilized, removed, or should emit warnings.

## Important APIs/data structures
- `Edition`: enumerates supported editions (`2015`, `2018`, `2021`, `2024`, `future`) and exposes stability/version metadata.
- `FixEdition`: parser-backed enum for edition migration helper modes.
- `Feature`: metadata record for one manifest cargo feature, including name, stability, docs path, and getter function.
- `features!` macro: generates the `Features` struct fields, feature accessors on `Feature`, and feature lookup logic.
- `Features`: runtime manifest feature context with `activated`, `nightly_features_allowed`, and `is_local`.
- Core `Features` APIs: `new`, `activated`, `require`, `require_with_hint`, `is_enabled`.
- `unstable_cli_options!` macro: generates the `CliUnstable` struct and CLI help inventory.
- `CliUnstable`: parsed `-Z` state with `parse`, `add`, `fail_if_stable_opt`, `fail_if_stable_opt_custom_z`, `fail_if_stable_command`, and implicit enabling logic.
- `GitFeatures` / `GitoxideFeatures`: structured config for `-Zgit` and `-Zgitoxide`.
- Utilities: `channel()` and `cargo_docs_link()`.

## Control flow
Manifest feature handling starts in `Features::new`, which records whether the current Cargo context permits nightly features and then calls `add` for each listed manifest feature. `add` resolves the feature through macro-generated lookup, rejects unknown or duplicated features, and then branches on `Status`: stabilized features emit warnings, unstable features require nightly and optional `allow-features` membership, and removed features hard-error with different wording for local vs non-local manifests. Call sites enforce specific gates through `require` or `require_with_hint`.

CLI unstable handling starts in `CliUnstable::parse`. It rejects all `-Z` usage on non-nightly channels, performs a first pass to establish `allow-features`, then parses every flag through `add`. `add` classifies each key into permanently unstable, stabilized-with-warning/error, or still-unstable behavior, parses optional values, and stores typed results into `CliUnstable`. After parsing, Cargo may auto-enable `gitoxide` from a test env var and may implicitly enable `build-dir-new-layout` when `fine-grain-locking` is selected. Downstream command/flag entry points call `fail_if_stable_opt*` or `fail_if_stable_command` to enforce `-Z unstable-options`-style gates.

## Dependencies
- Global execution context: `GlobalContext`.
- Resolver policy: `ResolveBehavior`.
- Error formatting/helpers: `CargoResult`, `indented_lines`.
- Serialization/parsing: `serde`, `FromStr`.
- Process/env utilities: `cargo_util::ProcessBuilder`, `std::env`.
- Observability: `tracing::debug`.

## Integration points
- Manifest parsing and validation depend on `Features` for `cargo-features` enforcement.
- Manifest structures such as `Manifest::feature_gate` and dependency serialization consult `Feature` and `CliUnstable`.
- CLI parsing populates `CliUnstable`, which other subsystems query via `GlobalContext::cli_unstable()`.
- Edition-aware behavior across Cargo uses `Edition` constants and helpers.
- Documentation and diagnostics link generation standardizes on `cargo_docs_link` and release-channel-sensitive `channel()`.

## Risks
- Policy is largely table-driven through macros; adding or stabilizing features requires coordinated updates in several generated surfaces.
- Feature names intentionally translate `-` to `_`; mismatches or missing entries yield user-facing policy errors rather than type errors.
- Environment variables such as `RUSTC_BOOTSTRAP`, `__CARGO_TEST_CHANNEL_OVERRIDE_DO_NOT_USE_THIS`, and `__CARGO_USE_GITOXIDE_INSTEAD_OF_GIT2` influence behavior and can complicate debugging.
- The `CliUnstable::add` match is long and manually curated; ordering and stabilization transitions are maintenance-sensitive.
- Implicit flag enablement means observed runtime behavior may not map one-to-one with the literal CLI flags a user passed.

## Test/build signals
- The `unstable_cli_options!` macro generates a `#[cfg(test)]` ordering test to keep `CliUnstable` fields lexicographically sorted.
- `gc.rs` and `manifest.rs` visibly depend on `Features`, `Feature`, `Edition`, and `CliUnstable`, showing this file is on core build and manifest-validation paths.
- Error messages are richly structured and include docs links, signaling heavy test coverage expectations even where tests are not shown in the extracted sections.
