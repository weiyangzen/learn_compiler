# Research: sources/cargo/tests/testsuite/lints/blanket_hint_mostly_unused.rs

## Purpose
This file tests the `cargo::blanket_hint_mostly_unused` lint, which warns or errors when `hint-mostly-unused` is applied too broadly across a profile rather than scoped to specific packages.

## Important APIs/Data Structures
- `project()` builds small manifests that place `hint-mostly-unused = true` in different profile locations.
- `p.cargo("check ...")` runs with `-Zprofile-hint-mostly-unused` and `-Zcargo-lints`.
- `masquerade_as_nightly_cargo(&["profile-hint-mostly-unused", "cargo-lints"])` enables the unstable feature gates expected by the parser.
- The tested manifest locations are `[profile.dev]`, `[profile.dev.package."*"]`, `[profile.dev.build-override]`, and workspace-level profile sections.

## Control Flow
- Four warning tests create increasingly different blanket-application sites and assert that Cargo emits the same conceptual warning with location-specific spans and help text.
- The final `deny` test raises the lint level to `deny` in `[lints.cargo]` and confirms that the same condition becomes a hard manifest-parse error.

## Dependencies
- `crate::prelude::*` for `#[cargo_test]`.
- `cargo_test_support::project` and `cargo_test_support::str` for fixture construction and snapshot matching.

## Integration Points
- Integrates the profile parser, lint engine, and nightly feature gating for `hint-mostly-unused`.
- Confirms Cargo can diagnose blanket use in both single-package and workspace manifests before compilation proceeds.

## Risks
- The lint relies on accurate span reporting for different profile table shapes; parser refactors could preserve the lint but break the targeted help ranges.
- Because the feature is unstable, changes to gate names or manifest syntax could invalidate these tests quickly.

## Test/Build Signals
- Warning cases continue through `[CHECKING]` and `[RUNNING] rustc`, proving the lint is non-fatal at `warn`.
- The `deny` case exits with status `101` and stops at manifest parsing, confirming lint severity is enforced early.
