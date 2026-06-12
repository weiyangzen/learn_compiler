# Research: sources/cargo/tests/testsuite/publish_lockfile.rs

## Purpose
This file verifies Cargo's modern default behavior of including `Cargo.lock` in packaged/published artifacts and documenting how the lockfile may be rewritten or warned on during packaging. It focuses on package-time lockfile semantics rather than upload mechanics: crate contents, workspace-root lockfile selection, warnings for yanked dependencies, and normalization of path/patch dependencies inside the packaged lockfile.

## Important APIs/Data Structures
- `pl_manifest(name, version, extra) -> String`: Local helper that generates a package manifest with the metadata needed to avoid unrelated publish warnings while allowing test-specific manifest fragments to be appended.
- `project()` and `git::repo(...)`: Create package directories and Git repositories for non-VCS and VCS packaging scenarios.
- `cargo_process(...)`: Lower-level command runner used when the test needs to drive Cargo directly from a Git repo root instead of through a `Project` wrapper.
- `Package::new(...).publish()`: Seeds registry state for dependency resolution, yanked versions, and workspace lockfile evolution.
- `publish::validate_crate_contents`: Opens the generated `.crate` archive and asserts the exact packaged file set.
- `std::fs::File`: Used to open packaged archives from `target/package/*.crate` for content validation.
- `basic_manifest`, `paths`, and `str![[...]]`: Helpers for subcrate manifests, filesystem roots, and output matching.

## Control Flow
- The file starts with a removed-feature regression test (`removed`) that proves the historical `publish-lockfile` cargo feature is no longer accepted and emits a targeted parse error.
- Core packaging tests (`package_lockfile`, `lock_file_with_library`, `lock_file_and_workspace`) create packages, run `cargo package`, and assert that `Cargo.lock` appears both in `package -l` output and inside the generated crate archive.
- Git-specific scenarios (`package_lockfile_git_repo`, `ignore_lockfile`, `ignore_lockfile_inner`) verify that lockfiles are archived together with `.cargo_vcs_info.json`, and that `.gitignore` rules do not suppress `Cargo.lock` from the packaged crate.
- Lockfile-rewrite diagnostics are exercised by `note_resolve_changes`, which creates path and patched dependencies, generates a lockfile, then confirms packaging emits notes when the packaged `Cargo.lock` has to substitute registry sources for local ones.
- Change-detection suppression tests (`outdated_lock_version_change_does_not_warn`, `no_warn_workspace_extras`) ensure Cargo does not over-warn when the package's own version changed or when unrelated workspace entries exist in the shared lockfile.
- Yanked-dependency handling is covered in two contexts:
  - `warn_package_with_yanked` expects `cargo package --no-verify` to warn when the locked version is yanked.
  - `warn_install_with_yanked` checks that `cargo install --locked` warns but preserves the locked yanked version, while unlocked install updates to a non-yanked version and stops warning.
- `use_workspace_root_lockfile` closes the file with a workspace-member scenario proving packaging uses the workspace-root `Cargo.lock` for both root and member crates and preserves the locked dependency version during verification.

## Dependencies
- Internal harness imports from `crate::prelude::*` provide the `cargo_test` macro and assertion helpers.
- `crate::utils::cargo_process` is required for command execution in Git repo scenarios where the plain `Project` wrapper is not the best fit.
- `cargo_test_support` modules provide:
  - registry seeding via `Package`,
  - temporary project and Git repository builders,
  - path helpers,
  - manifest helpers,
  - archive-content validation.
- Standard library dependency is limited to `std::fs::File`, used to inspect generated crate archives.

## Integration Points
- The file is tightly coupled to Cargo's package/archive pipeline rather than upload APIs. It validates what files land in `.crate` archives and what warnings are emitted while preparing them.
- Dependency resolution is an important seam: several tests assert how lockfiles are interpreted relative to registry updates, yanked releases, path dependencies, `[patch]` overrides, and workspace roots.
- Git integration matters because VCS metadata affects package contents and ignored-file behavior; these tests ensure the lockfile policy remains consistent across VCS and non-VCS projects.
- The install test extends the file's reach beyond `cargo package` to ensure lockfile yanked-version policy is consistent when consumers install a published crate with `--locked`.

## Risks
- Many assertions rely on exact packaged file lists. If Cargo changes archive defaults, introduces new metadata files, or reorders packaging messages, failures may be numerous even when behavior is intentionally updated.
- The tests assume current policy that `Cargo.lock` is included by default for packages in scope here. Any future policy split between library and binary crates would require broad rework of expectations.
- Lockfile warning tests can be sensitive to resolver behavior. Changes in how Cargo detects stale lockfiles, source substitutions, or yanked versions may alter both whether warnings appear and their wording.
- Workspace-root lockfile handling is subtle. Regressions here could quietly affect publish reproducibility for member crates, so this file is a key guardrail for cross-package consistency.

## Test/Build Signals
- Repeated success signals include `[PACKAGING]`, `[PACKAGED]`, `[VERIFYING]`, and `[COMPILING]`, showing that packaging plus verification succeeded.
- `package -l` output and `validate_crate_contents` checks are the strongest artifact-level signals because they verify the actual `.crate` contents rather than just console text.
- Warning-path tests for yanked dependencies and source rewrites are high-signal behavioral checks for reproducibility and user guidance.
- The removed-feature test provides a compatibility signal that deprecated unstable manifest knobs remain rejected with a clear migration message.
- The workspace-root lockfile scenario is especially valuable as an integration signal because it spans workspace resolution, lockfile location, archive generation, and verification.
