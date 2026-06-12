# Research: sources/cargo/tests/testsuite/hints.rs

## Purpose
This module tests Cargo's manifest `[hints]` table, especially how unknown hints and the unstable `mostly-unused` hint are validated, warned about, gated behind flags, and translated into rustc `-Zhint-mostly-unused` arguments for dependencies rather than the local package.

## Important APIs/data structures
The file uses published dummy packages to model third-party dependencies whose manifests may contain hints. Tests are built from `project()` fixtures and assertions on `cargo check` stderr. There are no custom structs; the important data model is the manifest space itself: `[hints]`, `[profile.dev.package.<name>] hint-mostly-unused`, and `[profile.dev] hint-mostly-unused`.

Nightly coverage relies on `.masquerade_as_nightly_cargo(&["profile-hint-mostly-unused"])` and on presence or absence of `-Zhint-mostly-unused` in emitted rustc command lines.

## Control flow
The file progresses from permissive to featureful cases. `empty_hints_no_warn()` establishes that an empty `[hints]` table is accepted silently. `unknown_hints_warn()` then shows unknown keys are treated as unused manifest keys. `hint_unknown_type_warn()` verifies the known `mostly-unused` hint still warns and is ignored if its value type is wrong.

The next step is feature gating. `hints_mostly_unused_warn_without_gate()` shows that a valid boolean hint is ignored unless Cargo is invoked with `-Zprofile-hint-mostly-unused`. The nightly-only tests then verify the positive path: dependency crates with the hint receive `-Zhint-mostly-unused`, while the local crate does not unless profile settings say so.

The last two tests check override precedence. A package-specific profile override for dependency `bar` disables the propagated hint even when `bar`'s manifest requests it, and a top-level profile override disables the hint on the current package even if its own `[hints]` table enables it.

## Dependencies
The module depends on Cargo's test prelude, test-support publishing and project helpers, and stderr snapshot utilities. It uses the dummy registry but no git or network-specific machinery.

## Integration points
This suite connects manifest parsing with compiler invocation. It verifies that Cargo distinguishes unknown manifest keys from recognized-but-gated hints, emits warnings at the right layer, and maps profile settings into rustc unstable flags only where appropriate. It also covers interactions between dependency manifests and consumer-side profile configuration.

## Risks
The tests are tightly bound to warning wording and to rustc command-line rendering in verbose mode. Because the hint is unstable, future flag renames or stabilization work would likely require broad updates. The semantics around whether the current package vs dependencies inherit hints are subtle, so regressions could look like either missing flags or accidental application to the wrong crate.

## Test/build signals
Signals are stderr snapshots containing warnings, registry download/build progress, and explicit `[RUNNING] rustc ... -Zhint-mostly-unused` command lines. Negative assertions with `with_stderr_does_not_contain` are as important as positive ones, since the file mainly proves that Cargo avoids applying unstable hint behavior in the wrong contexts.
