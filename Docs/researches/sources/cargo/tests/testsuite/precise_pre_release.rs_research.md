# Research: sources/cargo/tests/testsuite/precise_pre_release.rs

## Purpose
This file checks Cargo's unstable support for selecting prerelease versions with `cargo update --precise`. It draws the line between stable behavior, nightly-gated behavior, and semver range matching rules when prereleases are involved.

## Important APIs/Data Structures
- Registry `Package::new(...).publish()` seeds both release and prerelease crate versions.
- `p.cargo("update ... --precise ...")` is the main command under test.
- `.masquerade_as_nightly_cargo(&["precise-pre-release"])` simulates the feature gate required for unstable support.
- `p.read_lockfile()` validates the resolved version actually written into `Cargo.lock`.

## Control Flow
`requires_nightly_cargo` demonstrates that a stable-style invocation cannot update a dependency to a prerelease that is outside the declared requirement and emits the standard help text telling users to specify the prerelease explicitly in the manifest. `update_pre_release` repeats the scenario with `-Zunstable-options` and nightly masquerading, proving the lockfile can move from `0.1.1` to `0.1.2-pre.0`. The last two tests define the semver boundary conditions: prereleases lower than the selected release or at the excluded upper bound must not match, while in-range release and prerelease targets should update or downgrade successfully.

## Dependencies
- `crate::prelude::*` for the harness.
- `cargo_test_support::{project, str}` for project construction and stderr snapshots.
- Registry initialization and publishing for version selection.

## Integration Points
- `cargo update` resolver logic with `--precise`.
- Feature-gating for `precise-pre-release`.
- Semver/prerelease matching rules and the associated user-facing diagnostics.
- Lockfile mutation after successful updates or downgrades.

## Risks
- Prerelease matching is notoriously easy to get wrong at range boundaries.
- The tests assert current error/help text, so UX changes can break snapshots even if the resolver is still correct.
- The feature is unstable; gate handling and CLI shape may change while the behavior is evolving.

## Test/Build Signals
- Stable-mode failure is expected to exit with status 101 and mention that prereleases must be specified explicitly.
- Nightly-mode success is signaled by `[UPDATING]` or `[DOWNGRADING]` lines plus direct lockfile content checks.
- The unmatched cases verify that failed attempts do not perturb the existing lockfile entry.
