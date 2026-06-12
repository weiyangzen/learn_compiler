# Research: sources/cargo/tests/testsuite/profiles.rs

## Purpose

This file is the general Cargo profiles behavior suite. It checks manifest parsing, profile option translation to `rustc` flags, workspace/root scoping rules, warnings for ignored/deprecated options, unstable feature gating, and several regressions around stripping, LTO, debug info, per-package overrides, and profile-specific rustflags.

## Important APIs and Data Structures

- `project()` and `Package::new(...)`: Create local and registry-backed fixtures for testing profile behavior in isolation.
- `p.cargo(...).with_stderr_data(...).run()`: Core assertion pattern; nearly every test validates behavior through verbose command lines or manifest diagnostics.
- `check_opt_level_override(profile_level, rustc_level)`: Shared helper used by `opt_level_overrides`.
- `rustc_host()`: Used to verify strip behavior both with and without an explicit host target.
- `env::consts::DLL_PREFIX` / `DLL_SUFFIX`: Used in dependency override tests that assert dylib outputs on platform-specific names.

The important profile options exercised here include:

- `opt-level`, `debug`, `rpath`, `lto`, `panic`, `strip`
- unstable `rustflags`
- unstable `hint-mostly-unused`
- per-package profile overrides such as `[profile.release.package.bar]`
- workspace/root profile placement and virtual-manifest profile ownership

## Control Flow

The file is a collection of mostly independent regression tests grouped by feature area:

1. Basic option translation:
   - `profile_overrides`, `opt_level_override_0`, `debug_override_1`, `opt_level_overrides`, `debug_options_valid`.
   - These verify manifest values become the expected `rustc -C` arguments or are omitted when zero/none.
2. Scope and precedence:
   - `top_level_overrides_deps` checks root profile settings override dependency-local profile tables.
   - `profile_in_non_root_manifest_triggers_a_warning` and `profile_in_virtual_manifest_works` distinguish ignored member-local profiles from valid workspace-root profiles.
3. Validation and warnings:
   - `profile_lto_string_bool_dev`, `profile_panic_test_bench`, and `profile_doc_deprecated` cover parse-time failures or warnings for unsupported/deprecated entries.
4. Regressions around duplicate or incorrect builds:
   - `panic_unwind_does_not_build_twice` checks Cargo deduplicates equivalent panic settings.
   - `debug_0_report` ensures finished-line summaries correctly reflect no debuginfo.
5. Strip/LTO behavior:
   - `thin_lto_works`, `strip_works`, `strip_passes_unknown_option_to_rustc`, `strip_accepts_true_to_strip_symbols`, `strip_accepts_false_to_disable_strip`, `strip_debuginfo_in_release`, `strip_debuginfo_without_debug`, `do_not_strip_debuginfo_with_requested_debug`.
6. Unstable profile features:
   - `rustflags_works`, `rustflags_works_with_env`, and `rustflags_requires_cargo_feature`.
   - `profile_hint_mostly_unused_warn_without_gate` and `profile_hint_mostly_unused_nightly`.

Several tests rewrite the same fixture between runs with `change_file`, which is used to verify both parse-time and compile-time branches for unstable options.

## Dependencies

- `crate::prelude::*` for the Cargo integration-test harness.
- `cargo_test_support::{project, rustc_host, str}` plus `cargo_test_support::registry::Package`.
- Standard library `std::env` for platform-dependent library naming expectations.
- Nightly masquerading for unstable feature cases such as `profile-rustflags` and `profile-hint-mostly-unused`.

The file does not inspect Cargo internals directly; it depends on observed CLI behavior and compiler invocations.

## Integration Points

- Confirms Cargo’s manifest profile parser feeds the correct `rustc` flags.
- Validates workspace-level configuration rules that affect how member manifests are interpreted.
- Exercises interaction between Cargo’s profile defaults and explicit target selection (`--release`, `--target`, package overrides).
- Demonstrates that unstable profile knobs require both a nightly-like Cargo context and the correct feature opt-in or `-Z` flag.
- Uses registry dependencies to ensure per-package profile overrides affect dependency compilation rather than only local crates.

## Risks

- Assertions are tightly coupled to `rustc` CLI formatting and Cargo’s human-readable status lines; output churn can cause noisy failures.
- Some tests intentionally rely on Cargo forwarding invalid values to `rustc` (`strip = 'unknown'`), so changes in validation layering would alter expected failures.
- Feature-gated behavior around `profile-rustflags` and `hint-mostly-unused` can shift as features stabilize or semantics evolve.
- Platform-specific dylib naming assumptions in `top_level_overrides_deps` depend on `env::consts` staying aligned with actual artifact names.
- Summary-line assertions such as `[optimized]` vs `[unoptimized + debuginfo]` are compact but can hide subtler changes if Cargo alters presentation rules.

## Test and Build Signals

- Positive signals:
  - Expected `rustc` flags appear for profile options like `-C opt-level`, `-C debuginfo`, `-C lto`, `-C strip`, `-C rpath`, and unstable rustflags.
  - Workspace/profile placement emits the expected warning or succeeds when defined at the virtual root.
  - `panic = "unwind"` avoids duplicate library builds in `test --no-run`.
  - `hint-mostly-unused` is applied only to the targeted dependency crate when enabled.
- Negative signals:
  - Invalid or unstable options fail manifest parsing with clear feature-gate diagnostics.
  - Some tests assert the absence of `-C debuginfo` or `-C strip` when configuration should suppress them.
  - `profile_panic_test_bench` and `profile_doc_deprecated` lock in warning-only behavior rather than hard errors.

This file is the broad compatibility suite for how Cargo maps profile configuration to compiler behavior and user-facing diagnostics.
