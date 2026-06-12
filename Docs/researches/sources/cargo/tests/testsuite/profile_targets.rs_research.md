# Research: sources/cargo/tests/testsuite/profile_targets.rs

## Purpose

This file is a focused Cargo regression suite for profile selection across target kinds and commands. It verifies which profile Cargo assigns to normal crates, tests, benches, examples, binaries, dependencies, build dependencies, and build scripts when running `build`, `test`, `bench`, `check`, and `doc`, including `--release`, `--all-targets`, and `--profile=test`.

## Important APIs and Data Structures

- `all_target_project() -> Project`: Builds the canonical fixture used by all tests. The fixture encodes profile identity with distinct `codegen-units` values and includes a normal dependency (`bar`), a build dependency (`bdep`), a build script, lib/bin/example/test/bench targets, and profile/build-override tables.
- `cargo_test_support::project`, `Project::file`, `Project::build`: Used to synthesize the workspace and target graph entirely inline.
- `Project::cargo(...)`: Launches Cargo commands under test.
- `with_stderr_data`, `with_stderr_does_not_contain`, `run`: Assert exact or negative matches on verbose compiler/build-script output.
- `str![[...]]` with `.unordered()`: Stores expected multi-line diagnostics while tolerating ordering differences.

The central data model is implicit in the fixture manifest:

- Profile tables: `dev`, `release`, `test`, `bench`, plus `dev.build-override` and `release.build-override`.
- Target categories: lib, bin, example, integration test, benchmark, build script, dependency, build-dependency.
- Expected `rustc` command lines: profile choice is inferred from flags such as `-C codegen-units`, `-C opt-level`, `-C debuginfo`, `-C panic=abort`, and whether Cargo emits `link` or `metadata`.

## Control Flow

The file follows one reusable-fixture pattern:

1. `all_target_project()` constructs a multi-target package graph whose profile differences are externally visible in verbose logs.
2. Each `#[cargo_test]` runs one Cargo command variant against that fixture.
3. The test matches emitted `rustc`, `rustdoc`, or build-script execution lines against a hand-written expectation block.
4. Most commands are run twice to assert freshness/caching on the second invocation.

Coverage by test:

- `profile_selection_build` and `profile_selection_build_release`: Baseline `build` profile routing for normal and release builds.
- `profile_selection_build_all_targets` and `_release`: Full multi-target builds, including duplicate compilations caused by panic/non-panic distinctions.
- `profile_selection_test` and `_release`: `test` behavior, including test binaries and doctests.
- `profile_selection_bench`: `bench` profile routing into optimized test-like invocations.
- `profile_selection_check_all_targets`, `_release`, and `_test`: `check` emits metadata-only artifacts where possible and varies profiles by mode.
- `profile_selection_doc`: `doc` mixes `rustdoc` metadata compilation with build-script/dependency preparation.

The long comment blocks above each test are substantive: they document Cargo’s expected profile matrix for each command and explain why particular dependencies are rebuilt under different panic or mode combinations.

## Dependencies

- Internal test prelude via `crate::prelude::*`, especially the `#[cargo_test]` harness.
- `cargo_test_support::{Project, basic_manifest, project, str}`.
- `rustc` and `rustdoc` verbose output formats, because the assertions are log-driven.
- Build-script environment variables `PROFILE`, `DEBUG`, and `OPT_LEVEL`, which are printed by `build.rs` and then matched in stderr.

There are no direct dependencies on broader repository modules beyond the common Cargo test harness.

## Integration Points

- Exercises Cargo’s unit graph/profile resolution logic by observing final compiler invocations rather than calling internals directly.
- Validates interaction between top-level profiles and `build-override` profiles.
- Confirms how Cargo integrates build scripts, build dependencies, doctests, and metadata-only `check` units into profile selection.
- Uses `basic_manifest` to create helper crates, so the test remains aligned with the shared fixture conventions used elsewhere in Cargo tests.

## Risks

- The tests are intentionally brittle with respect to `rustc` flag shape and Cargo verbose logging. Legitimate compiler or logging changes can require bulk expectation updates.
- Several behaviors are noted as surprising or historical quirks, such as bench dependencies compiling in `dev` mode for some cases and build-script “plugin” logic suppressing panic settings.
- Freshness assertions depend on exact reuse behavior; changes in fingerprinting or artifact emission can flip `FRESH` vs rebuild outcomes.
- Because profile identity is encoded through `codegen-units`, any future normalization or omission of equivalent flags could reduce observability.

## Test and Build Signals

- Positive signals:
  - `build`, `test`, `bench`, `check`, and `doc` emit expected `rustc`/`rustdoc` lines with the correct profile-specific flags.
  - Second invocations usually yield `[FRESH]` output.
  - Build scripts print expected `PROFILE`, `DEBUG`, and `OPT_LEVEL` values.
- Negative signals:
  - Some tests assert the absence of `-C debuginfo=0`, confirming Cargo omits zero-valued flags instead of printing them.
  - `check` tests distinguish `--emit=metadata` from `--emit=link`, which is a key regression signal for mode selection.

This file is primarily a behavior lock for Cargo’s profile-to-unit mapping across the full target surface.
