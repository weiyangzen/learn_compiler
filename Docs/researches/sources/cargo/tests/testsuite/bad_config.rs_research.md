# Research: sources/cargo/tests/testsuite/bad_config.rs

## Purpose

This test file is Cargo's broad negative-validation suite for malformed configuration and manifest inputs. It exercises how Cargo rejects invalid `.cargo/config.toml`, malformed `Cargo.toml`, broken `Cargo.lock`, invalid dependency/source declarations, and target-resolution mistakes, while also checking which legacy spellings still warn instead of failing.

## Important APIs and Data Structures

- `#[cargo_test]` marks each scenario as an integration-style Cargo test.
- `project()` and the builder-style `Project` API construct isolated fixture directories with specific manifest/config/lockfile contents.
- `Package::new(...).publish()` and `registry::init()` create registry-backed cases for dependency resolution and source replacement failures.
- `p.cargo(...)` creates a command harness with expectations such as `.with_status(...)`, `.with_stderr_data(...)`, `.with_stdout_data(...)`, `.replace_crates_io(...)`, `.masquerade_as_nightly_cargo(...)`, and `.run()`.
- Helper inputs from `cargo_test_support` include `basic_manifest`, `basic_bin_manifest`, `rustc_host`, and `str!` for normalized golden-output assertions.
- `bad_target_name_project(...)` is the main local helper. It manufactures a project with a deliberately confusing target name/path pairing so the later tests can validate Cargo's target auto-discovery diagnostics consistently across bins, examples, tests, and benches.

## Control Flow

The file is organized as a sequence of focused failure families rather than a shared harness:

1. Early tests validate low-level config parsing failures, such as wrong TOML types in `.cargo/config.toml`, unsupported TOML floats/datetimes, and global config parse failures.
2. A second group validates lockfile parsing and semantic checks, including malformed TOML, duplicated package entries, invalid sources, and permissive handling of certain dependency strings in lockfiles.
3. Manifest-shape tests then cover duplicate target names, missing required package fields, malformed overrides, empty dependency specs, ambiguous dependency declarations, and invalid profile/dependency field types.
4. A large middle section checks legacy underscore spellings such as `dev_dependencies`, `build_dependencies`, `crate_type`, `default_features`, and `proc_macro`, verifying the split between warning behavior on older editions and hard errors on edition 2024, plus redundancy rules when both spellings appear.
5. Another cluster validates source configuration and dependency URL handling, such as bad `replace-with` graphs, invalid source URLs, conflicting `git`/`path` declarations, ignored git keys, GitHub pull-request URLs, and fragments in git URLs.
6. Later tests validate config-only keys misplaced into manifests, HTTP/build/target config type mismatches, source redefinition, trim-path parsing, and target links override restrictions.
7. The final block concentrates on target resolution: bad target names, missing inferred target files, likely-mistyped directory names, duplicate candidate entrypoints, nonexistent explicit paths, and explicit paths that point at directories, sometimes with helpful entrypoint suggestions.

Each test follows the same pattern: construct a minimal project, run a Cargo subcommand such as `check`, `bench`, or `test`, and assert the exact error or warning surface Cargo should expose.

## Dependencies

- Internal test prelude from `crate::prelude::*`.
- `cargo_test_support` fixtures and helpers, especially `Project`, `project`, `Package`, `registry`, `str!`, `basic_manifest`, `basic_bin_manifest`, and `rustc_host`.
- Cargo subcommands under test, primarily `check`, with additional coverage for `publish`, `bench`, and target-specific command paths.
- Host/platform information via `rustc_host()` for platform-target dependency table tests.
- Nightly-only behavior in the trim-paths case via `.masquerade_as_nightly_cargo(&["trim-paths"])`.

## Integration Points

- Config loader: tests assert how `.cargo/config.toml` keys are parsed, typed, and surfaced in diagnostics.
- Manifest parser: many cases validate schema enforcement for package metadata, targets, dependency declarations, and legacy field aliases.
- Lockfile parser: malformed and semantically inconsistent `Cargo.lock` inputs are checked independently of compilation.
- Source and registry resolution: source replacement graphs, registry URLs, git URLs, and dependency source disambiguation are all validated here.
- Edition-specific manifest semantics: the 2024-edition tests confirm where Cargo upgraded deprecations into hard errors.
- Target auto-discovery and explicit path resolution: the later tests ensure manifest target metadata integrates correctly with filesystem layout inference and user-facing help messages.

## Risks

- This file locks down a large amount of exact diagnostic wording. Legitimate refactors to error formatting can cause widespread test churn.
- The mix of config parsing, manifest parsing, resolver behavior, and target resolution means failures here can originate from several independent Cargo subsystems, making regressions harder to localize.
- Some cases are environment-sensitive by design, such as host-target table tests and git backend differences guarded by `cargo_uses_gitoxide()`.
- Public-network or URL-shaped scenarios risk drifting if Cargo's transport layer or GitHub-specific hinting changes.
- The legacy-field coverage is edition-sensitive; future manifest-edition changes will likely require synchronized updates across many warning/error expectations.

## Test/Build Signals

- Exit status `101` is the dominant failure signal for invalid manifest/config/target cases, while successful warning-only cases continue through `[CHECKING]` and `[FINISHED]`.
- Warning-only tests signal backwards-compatibility behavior, especially for deprecated underscore spellings prior to edition 2024.
- Hard-error tests for edition 2024 show where compatibility shims have intentionally ended.
- Registry-backed tests that emit `[LOCKING]`, `[UPDATING]`, `[DOWNLOADING]`, or `[COMPILING]` prove the input passed parsing and failed later in source-resolution or build phases.
- The target-resolution tail of the file is effectively a build-planning signal suite: Cargo must reject nonexistent or directory-valued target paths before compilation begins, often with corrective help text.
