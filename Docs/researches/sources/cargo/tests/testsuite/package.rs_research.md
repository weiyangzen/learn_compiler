# Research: sources/cargo/tests/testsuite/package.rs

## Purpose
This file is the main integration test suite for `cargo package`. It exercises the end-to-end packaging pipeline across ordinary crates, workspaces, local and registry dependencies, VCS state, include/exclude rules, symlinks, path normalization, generated manifests, file size reporting, and package verification. The early tests (`simple`, `metadata_warning`, `package_verbose`, `package_verification`) establish the baseline package flow, while the much larger body of tests extends that baseline into platform, workspace, and regression scenarios.

## Important APIs/data structures
- `project()`, `Project`, and `ProjectBuilder` from `cargo_test_support` are the core fixtures. Tests build synthetic crates and workspaces by chaining `.file(...)` calls and ending with `.build()`.
- `p.cargo(...)` and `cargo_process(...)` create command runners for Cargo subcommands. The fluent assertions `.with_stderr_data(...)`, `.with_stdout_data(...)`, `.with_status(...)`, `.arg(...)`, `.cwd(...)`, and `.run()` define the expected behavior.
- `git::repo(...)` and `paths::root()` are used to construct VCS-backed repositories so packaging can validate `.cargo_vcs_info.json`, dirty working trees, submodules, and repository-root discovery.
- `validate_crate_contents(...)` is the main archive assertion helper. Tests open the generated `.crate` file with `File::open(...)` and validate the member list and, when needed, rewritten file contents such as `Cargo.toml` or `.cargo_vcs_info.json`.
- `GzDecoder` and `tar::Archive` support direct archive inspection for lower-level checks beyond the standard helper.
- Local helper functions organize repeated setup and assertions:
  - `include_exclude_test(...)` builds many file-layout permutations to validate manifest glob semantics.
  - `verify_packaged_status_line(...)` parses the `Packaged` status line and checks humanized compressed and uncompressed sizes.
  - `init_and_add_inner_target(...)` prepares a fixture that distinguishes the reserved top-level `target/` directory from ordinary files or nested directories named `target`.
  - `workspace_with_local_deps_project(...)`, `workspace_with_local_deps_packaging_one_fails_project(...)`, and `workspace_with_local_dep_already_published_project(...)` encapsulate multi-package dependency graphs used by several workspace packaging tests.

## Control flow
Most tests follow a common pattern:
1. Build an isolated package or workspace fixture.
2. Run `cargo package` or `cargo package --list`, sometimes with flags like `--no-verify`, `-v`, `--features`, or package selectors.
3. Assert stderr/stdout/status precisely, including warnings, verification output, and failure diagnostics.
4. For archive-sensitive cases, open `target/package/*.crate` and verify included files or rewritten manifest data.

Within that common pattern, the file is organized around several behavioral clusters visible from the test inventory:
- Baseline packaging and metadata checks: `simple`, `metadata_warning`, `package_verbose`, `package_verification`.
- Reserved-file and manifest validation: `vcs_file_collision`, `orig_file_collision`, `path_dependency_no_version`, `git_dependency_no_version`, edition tests, readme/license path tests, and versionless-package coverage.
- File selection semantics: `exclude`, `include`, `include_exclude_test`, `gitignore_patterns`, `gitignore_negate`, implicit Cargo.toml/readme/license inclusion, dotfile handling, and discovery tests for inferred or explicit `build.rs`, `lib`, and other targets.
- Filesystem and VCS edge cases: git submodules, symlinks, broken symlinks, filesystem loops, dirty repositories, deleted worktrees, case normalization, long filenames, FIFOs, and `git core.symlinks` behavior.
- Workspace packaging flows: packaging all members, packaging one member, local dependency ordering, already-published local dependencies, renamed or capitalized members, registry inference, cyclic/unpublished dependencies, and per-member verification behavior.
- Output and determinism checks: file size accounting, reproducible output, deterministic build targets, and package listing behavior.

The helper `verify_packaged_status_line(...)` shows one representative internal assertion style: it extracts the single `Packaged` line from captured stderr, converts expected byte counts through `cargo::util::HumanBytes`, and compares Cargo's rendered summary string exactly. That indicates the suite treats CLI presentation as part of the stable contract, not just success/failure.

## Dependencies
- Standard library: `std::fs`, `File`, `read_to_string`, and `Path` for direct fixture and archive inspection.
- Test harness glue from `crate::prelude::*` and `crate::utils::cargo_process`.
- `cargo_test_support` modules for fixture creation, git repositories, registry publishing, path helpers, target-specific helpers, and output matching.
- `flate2` and `tar` for decompressing and inspecting generated crate archives.
- `cargo::util::HumanBytes` inside the file-size helper for validating formatted size output.

## Integration points
- Exercises Cargo's packaging command as an external CLI contract, not just internal library behavior.
- Crosses into manifest rewriting by checking that packaged `Cargo.toml` differs from source when path or git dependencies are normalized for publication.
- Integrates packaging with registry resolution by initializing test registries, publishing fake packages, and verifying how local dependencies are prepared for upload.
- Integrates with VCS metadata generation through `.cargo_vcs_info.json`, dirty-tree checks, submodules, and repository-root detection.
- Integrates with workspace resolution and verification by packaging multiple members and checking the order and conditions under which dependencies are packaged, unpacked, and compiled.

## Risks
- This file is extremely broad and assertion-heavy. Small CLI wording changes, path formatting changes, or archive ordering changes can break many tests at once.
- Several behaviors are platform-sensitive: symlinks, case normalization, Windows filename restrictions, long paths, FIFOs, and VCS layout assumptions can become flaky if the harness or OS behavior changes.
- Helper-generated fixtures encode subtle packaging rules. Changes to include/exclude glob handling, target auto-discovery, or manifest rewriting can invalidate multiple distant tests at once, making failures noisy and time-consuming to triage.
- Workspace packaging tests depend on carefully staged registry and local-dependency state. A resolver or lockfile-generation change can surface as a packaging failure even when the archive logic itself is correct.

## Test/build signals
- Positive-path tests consistently expect `[PACKAGING]`, `[PACKAGED]`, `[VERIFYING]`, `[COMPILING]`, and `[FINISHED]` lines, showing that successful packaging usually includes a full verification build unless `--no-verify` is passed.
- `package -l` and archive validation are both used as signals: listing checks the planned package surface, while `validate_crate_contents(...)` checks the actual generated artifact.
- Failure-path tests emphasize high-fidelity diagnostics, especially for manifest validation, reserved filenames, missing versions on local dependencies, dirty repositories, and workspace dependency resolution.
- File-size-specific tests treat the `Packaged` status line as a build signal with exact file counts and human-readable size formatting.
