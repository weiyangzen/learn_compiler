# Research: sources/cargo/tests/testsuite/required_features.rs

## Purpose
This file validates Cargo's `required-features` gate across all target kinds that support it: binaries, examples, tests, benches, installable targets, and `cargo run`. It checks both gating semantics and user-facing diagnostics, including multiple required features, dependency-feature requirements like `bar/a`, renamed dependency features, skipped target compilation, and truncation of large install warnings.

## Important APIs/data structures
- `project()` is the only fixture builder needed because the file models behavior entirely through synthetic manifests and source trees.
- `assert_has_installed_exe` and `assert_has_not_installed_exe` from `cargo_test_support::install` verify what `cargo install` actually placed in `CARGO_HOME/bin`.
- `is_nightly()` gates benchmark coverage because bench support remains nightly-only in the harness.
- `paths::cargo_home()` is used for installation-state assertions, while `str![[...]]` plus `with_stderr_data`, `with_stdout_data`, and `with_status` pin down command behavior and diagnostics.

## Control flow
- The file is organized by command surface. Early tests cover `cargo build` for bins and examples, first with default features, then explicit features, then multiple required-feature combinations.
- The next block repeats the same matrix for `cargo test` and nightly-only `cargo bench`, showing an important behavioral split: generic `test`/`bench` commands silently skip targets whose required features are unavailable, but directly selecting the gated target produces a hard error.
- Installation tests then check both the "no selectable binaries/examples" warning path and the hard-error path when the user explicitly selects a gated target such as `--bin foo` or `--example foo`.
- `dep_feature_in_toml()` and `dep_feature_in_cmd_line()` move from package-local features to dependency features, proving that `required-features = ["bar/a"]` can be satisfied either by manifest defaults or by command-line feature selection.
- `test_skips_compiling_bin_with_missing_required_features()` is a targeted regression: `cargo test` and `cargo bench` should not compile a gated binary at all when its features are absent, avoiding unrelated compile failures from that binary's source.
- The closing tests cover `cargo run`, ambiguity when multiple binaries exist, renamed dependency features (`a1/f1` must use the renamed dependency key), and truncation of install warnings when many gated targets exist.

## Dependencies
- Internal harness dependency: `crate::prelude::*`.
- Test support: install assertion helpers, `is_nightly`, `paths`, `project`, and `str`.
- The file depends on Cargo command implementations for `build`, `test`, `bench`, `install`, `uninstall`, `run`, and target filtering flags such as `--bin`, `--example`, `--test`, `--bench`, `--bins`, and `--examples`.

## Integration points
- Exercises manifest parsing for `required-features` on multiple target tables.
- Exercises feature resolution, including package-local defaults, command-line activation, dependency features, and renamed dependency feature names.
- Exercises command-specific target selection rules: some commands skip gated targets when doing broad discovery, while direct target selection must error.
- Exercises installer UX by checking both filesystem side effects and the warning text Cargo emits when selected features expose no installable binaries.

## Risks
- This file encodes command-specific semantics, not just feature semantics. Refactors that unify target selection logic may accidentally erase the distinction between "skip quietly" and "hard error when explicitly selected."
- The install-warning cases are output-sensitive and large; changes in warning ordering, truncation thresholds, or suggestion formatting can break snapshots.
- Dependency-feature cases such as `bar/a` and renamed dependency keys (`a1/f1`) are easy to regress if feature names are canonicalized to package names too early.
- Bench coverage is conditional on nightly support, so regressions there may be missed if the suite is run in a reduced environment.

## Test/build signals
- Positive signals include successful `build`, `test`, `bench`, `install`, and `run` invocations when the necessary features are active, plus filesystem checks confirming which binaries were installed.
- Negative signals include explicit required-feature errors for directly selected gated targets, no-op broad commands that intentionally produce no output targets, and skipped-target behavior that avoids compiling invalid gated binaries.
- Regression-specific signals include the renamed-feature runtime output (`a1 f1`, `a2 f2`) and the truncated install warning that summarizes many gated targets instead of printing an unbounded list.
