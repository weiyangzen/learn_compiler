# Research: sources/cargo/tests/testsuite/new.rs

## Purpose
This testsuite file validates `cargo new` behavior for package layout generation, VCS initialization, naming rules, edition defaults, warning/error messages, and a variety of platform-sensitive edge cases.

## Important APIs/Data Structures
- `cargo_process(...)`: helper for invoking Cargo commands outside the fluent `project()` builder pattern.
- `create_default_gitconfig()`: writes a home-directory `.gitconfig` so tests can control Git default-branch behavior.
- `paths::root()` and `paths::home()`: locate the sandboxed test workspace and synthetic home directory.
- `fs::{create_dir, read_to_string, write}` and `git2::Repository`: verify generated files and repository state.
- Snapshot assertions via `str![[...]]` on creation, warning, and error output.

## Control Flow
The file is a sequence of focused `#[cargo_test]` cases. Early tests verify successful library/binary creation, VCS setup, and generated starter code. The middle section stresses argument validation and package naming rules, including reserved words, std-lib names, Windows filenames, non-ASCII names, invalid Unicode XID characters, and unknown flags. Later tests cover config precedence, subpackage Git inheritance, explicit package names, edition selection and defaults, lockfile stability, Git default branch behavior, invalid UTF-8 ignore files, and path warnings for invalid characters.

## Dependencies
- `crate::prelude::*`
- `crate::utils::cargo_process`
- `cargo_test_support::{paths, str}`
- Standard library `env`, `fs`, `File`
- `git2` for repository-reference inspection in default-branch tests

## Integration Points
This file exercises Cargo's project scaffolding templates, CLI parsing, package-name validation rules, VCS integration with Git and Mercurial, home-directory config loading, edition defaults, and generated file contents such as `.gitignore`, `Cargo.toml`, starter source, and `Cargo.lock`.

## Risks
These tests are coupled to user-facing diagnostics and template contents, so even benign copy edits can cause churn. Platform-specific branches for Windows, Unix, and `hg` availability mean some regressions can hide unless tested in the right environment. The file also encodes the current default edition, making it a deliberate tripwire when Cargo updates that default.

## Test/Build Signals
Signals include exact stderr snapshots, existence and contents of generated files, successful follow-up `cargo build` runs, lockfile stability across repeated builds, Git HEAD reference checks, and error handling for invalid input. Together they provide high-value coverage for the `cargo new` user experience.
