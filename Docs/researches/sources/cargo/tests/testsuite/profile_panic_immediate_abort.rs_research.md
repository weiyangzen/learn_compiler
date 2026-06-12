# Research: sources/cargo/tests/testsuite/profile_panic_immediate_abort.rs

## Purpose
This file validates gating for `panic = "immediate-abort"` in Cargo profiles. It distinguishes invalid ungated usage in manifests or config files from valid nightly-enabled usage through manifest features or CLI flags.

## Important APIs/Data Structures
- The profile field under test is `[profile.dev] panic = "immediate-abort"`.
- `masquerade_as_nightly_cargo(&["panic-immediate-abort"])` simulates a nightly cargo binary with the relevant unstable feature available.
- Two enablement mechanisms are exercised: `cargo-features = ["panic-immediate-abort"]` in `Cargo.toml` and CLI `-Z panic-immediate-abort`.
- Verbose build output is used to confirm rustc receives `-C panic=immediate-abort -Z unstable-options`.

## Control Flow
The first two tests intentionally fail: one places `panic = "immediate-abort"` in the manifest without the feature gate, and the other places it in `.cargo/config.toml`. Both should produce targeted feature-required diagnostics, but with different top-level error contexts (`failed to parse manifest` vs `config profile ... is not valid`). The final two tests are nightly-only and show the two accepted activation modes. In each success case, Cargo should compile normally and pass the immediate-abort panic strategy through to rustc.

## Dependencies
- `crate::prelude::*` for test harness support.
- `cargo_test_support::{project, str}` for temporary project setup and stderr assertions.
- No registry or workspace helpers are needed because the scenarios are single-crate profile parsing tests.

## Integration Points
- Manifest feature gating for unstable Cargo features.
- Config-profile validation path for unstable profile settings.
- Rustc command construction for the panic strategy and accompanying unstable options.

## Risks
- The same unstable feature is validated through two different input channels, so parser and config-layer behavior must remain consistent.
- These tests snapshot exact error contexts; refactors that reroute validation may change wording or where the error is reported.
- Because the success tests are nightly-only, stable-only CI may not exercise the actual rustc flag propagation path.

## Test/Build Signals
- Failure cases require status 101 and explicitly mention `feature 'panic-immediate-abort' is required`.
- Success cases require verbose rustc output containing `-C panic=immediate-abort -Z unstable-options`.
- The distinction between manifest and config failure messages confirms Cargo reports the right source of invalid configuration.
