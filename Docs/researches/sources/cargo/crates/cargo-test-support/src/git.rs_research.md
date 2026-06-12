# Research: sources/cargo/crates/cargo-test-support/src/git.rs

## Purpose
Wraps `git2` and project-fixture utilities to make it easy for Cargo tests to create, populate, commit, and manipulate temporary git repositories.

## Important APIs/Data Structures
- `RepoBuilder`: staged repository constructor holding a `git2::Repository` plus files to commit.
- `Repository`: thin wrapper exposing `root`, `url`, and `revparse_head`.
- Top-level helpers `repo`, `init`, `new`, `new_repo`, `add`, `add_submodule`, `commit`, `tag`, and `cargo_uses_gitoxide`.

## Control Flow
- `repo`/`RepoBuilder::init` create the directory, initialize a git repository, and apply default git config.
- `RepoBuilder::file` writes a file and records it for the initial commit, while `nocommit_file` and `nocommit_symlink_dir` leave content only in the worktree.
- `RepoBuilder::build` stages recorded files, writes the index/tree, and creates an initial commit.
- `new` and `new_repo` build a Cargo project fixture first, then initialize and commit it as a git repository.
- `default_search_path` runs once to isolate git config lookup into a blank search path under the test root.
- `add`, `commit`, `tag`, and `add_submodule` are imperative helpers for later repository mutations.

## Dependencies
- `crate::{Project, ProjectBuilder, SymlinkBuilder, project}`
- `crate::paths::CargoPathExt`
- `git2`
- `url::Url`
- `std::fs`
- `std::sync::Once`

## Integration Points
- Bridges the generic project builder in [src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/lib.rs) with git-specific scenarios.
- Uses the test root from [src/paths.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/paths.rs) to keep git configuration hermetic.
- Supports tests involving git dependencies, submodules, and potentially the gitoxide backend toggle.

## Risks
- Many helpers panic on filesystem or git errors, which is fine for tests but brittle for reuse.
- `default_search_path` uses unsafe `git2` global state mutation once per process; that must stay consistent with concurrent tests.
- Submodule helper assumes a particular fetch/check-out flow and local URL formatting.

## Test/Build Signals
- Repository creation and commit success are direct prerequisites for Cargo git-dependency tests.
- `cargo_uses_gitoxide` exposes a global backend toggle that can change behavior without changing test code.
