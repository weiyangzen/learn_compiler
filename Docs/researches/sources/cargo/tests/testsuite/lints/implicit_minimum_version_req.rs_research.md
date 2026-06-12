# Research: sources/cargo/tests/testsuite/lints/implicit_minimum_version_req.rs

## Purpose
This file is the focused suite for the `cargo::implicit_minimum_version_req` lint. It checks when dependency version requirements are considered insufficiently explicit about their minimum supported version and when they should be accepted without warning.

## Important APIs/Data Structures
- `Package::new(...).publish()`: publishes registry fixtures with known versions for resolution.
- `project()` and `basic_manifest()` create local, path, and git dependency setups.
- `git::new(...)` creates git-backed dependencies for git-plus-version cases.
- The suite exercises dependency tables across `[dependencies]`, `[dev-dependencies]`, `[build-dependencies]`, target-specific dependency tables, and `[workspace.dependencies]`.

## Control Flow
- Early tests cover the core classification logic: plain `"1"` and `"1.0"` warn; `"1.0.0"` does not.
- Additional cases widen the requirement grammar: detailed dependency objects with `version = "1"`, comparator forms like `>=1.0`, mixed requirement lists, and non-warning forms like `<2.0`, `<=2.0`, `1.*`, `1.0.*`, `>1.0`, `~1.0`, and exact `=1`.
- Separate tests confirm path-only and git-only dependencies do not warn, but path/git dependencies with an explicit registry `version` field do.
- The file then verifies the lint across dev, build, and target-specific dependency sections, including target table names with unusual spacing.
- Workspace tests confirm warnings arise on `[workspace.dependencies]`, that inherited lints still report on the workspace manifest, and that the warning composes with `unused_workspace_dependencies`.
- The final `deny` case ensures the lint becomes a manifest parse error at deny level.

## Dependencies
- `crate::prelude::*`.
- `cargo_test_support` helpers for projects, git fixtures, registry publication, manifests, and stderr matching.

## Integration Points
- Integrates Cargo's manifest parser, SemVer requirement parser, lint engine, workspace dependency support, and dependency-source handling for registry/path/git combinations.
- Exercises both package manifests and workspace manifests, making it relevant to Cargo's inheritance and multi-manifest diagnostics pipeline.

## Risks
- The boundary between "implicit minimum" and "explicit enough" is semantic, not syntactic only. Changes in Cargo's version-requirement normalization could silently alter which forms warn.
- Workspace interactions are easy to miss: the suite shows that an unused workspace dependency can still independently trigger this lint.
- The target-table spacing cases imply the parser must preserve accurate spans even for oddly formatted target selectors.

## Test/Build Signals
- Warning cases continue into fetch/lock/download output, showing the lint is advisory at `warn`.
- Non-warning cases still assert successful dependency resolution, which distinguishes parser acceptance from lint acceptance.
- The `deny` case exits with `101` and reports a manifest parse failure, confirming lint severity is enforced before build execution.
