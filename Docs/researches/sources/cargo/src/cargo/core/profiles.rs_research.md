# Research: sources/cargo/src/cargo/core/profiles.rs

## Purpose
This module constructs Cargo compilation profiles by merging built-in defaults, manifest profiles, and `.cargo/config` overlays, then resolving inheritance and per-package/build overrides into immutable `Profile` values used to form compile units.

## Important APIs/Data Structures
- `Profiles`: top-level collection containing global incremental override state, directory names, `ProfileMaker`s, original TOML profiles, requested profile name, and rustc host triple.
- `ProfileMaker`: merges a default `Profile` with TOML data and applies override precedence.
- `Profile`: resolved compiler settings such as `opt_level`, `lto`, `debuginfo`, `panic`, `strip`, `rustflags`, and `trim_paths`.
- `DebugInfo` and `Strip`: wrappers that allow deferred optimization decisions before final unit construction.
- `UnitFor`: sticky context object describing host/build/test/artifact semantics when selecting a profile.
- Validation helpers: `merge_config_profiles`, `validate_packages_unique`, `validate_packages_unmatched`, `get_config_profile`.

## Control Flow
- `Profiles::new` reads global incremental overrides, merges config profiles onto manifest profiles, seeds root dev/release defaults, overlays predefined test/bench/doc inheritance, recursively resolves inheritance chains, and verifies the requested profile exists.
- `process_chain` walks `inherits` links, detects cycles/missing parents, and merges child TOML onto the inherited `ProfileMaker`.
- `get_profile` starts from the requested `ProfileMaker`, applies package/build override precedence, then adjusts panic strategy, Apple split debuginfo defaults, global incremental overrides, and disables incremental for non-local packages.
- `ProfileMaker::get_profile` applies base TOML, host defaults for build/proc-macro paths, and then package/build overrides via `merge_toml_overrides`.
- `UnitFor` propagates host/host-feature/artifact-target context through the dependency graph so downstream units can select the correct profile and feature domain.
- Validation routines check for ambiguous package override specs and warn on manifest override specs that match no resolved package.

## Dependencies
- Core types: `Workspace`, `Resolve`, `PackageId`, `PackageIdSpec`, `Target`, `Unit`, `CompileKind`, `CompileTarget`, `Artifact`.
- Feature/profile schema types from `cargo_util_schemas::manifest`.
- Utility support: `validate_profile`, `closest_msg`, `context`, `CargoResult`.
- Shell/reporting integration for warnings from config validation and unmatched overrides.

## Integration Points
- Feeds resolved `Profile` objects into unit graph construction and rustc invocation setup.
- Uses `PackageIdSpecQuery` matching to apply `[profile.*.package]` overrides against the resolved graph.
- Reads unstable feature toggles and config state from `Workspace`/`GlobalContext`.
- `UnitFor::map_to_features_for` links profile selection to feature-resolution domains for artifact and host dependencies.

## Risks
- Inheritance and override ordering are subtle; precedence regressions can silently change compiler flags across entire builds.
- Host/build-script defaults intentionally diverge from target defaults, so misuse of `UnitFor` can cause duplicate units or incorrect reuse.
- Config-only profiles are merged iteratively through inherited chains; missing or invalid config state can surface as late profile lookup errors.
- Deferred debuginfo/strip behavior is an optimization hook, so code assuming fully finalized values too early can miscompile unit deduplication.

## Test/Build Signals
- The file uses many `bail!` validations for inheritance loops, illegal root `inherits`, unmatched/multiply-matched overrides, and invalid config profiles.
- Warnings are emitted for config validation warnings and manifest package specs that do not match the resolved graph.
- There is no inline `#[cfg(test)]` module here; behavior is guarded through validation code paths, assertions, and higher-level build tests.
