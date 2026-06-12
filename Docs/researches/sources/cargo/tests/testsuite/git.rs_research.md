# Research: sources/cargo/tests/testsuite/git.rs

## Purpose
This file is Cargo's broad git-integration regression suite. It verifies that git dependencies resolve, fetch, cache, update, rebuild, package, and fail correctly across branches, tags, revs, submodules, worktrees, CLI-vs-libgit2 backends, force-pushes, corrupted checkouts, and platform-specific path or transport edge cases.

## Important APIs/Data Structures
- `git::new(...)` and `git::new_repo(...)` are the dominant fixture builders. They create real local git repositories that tests mutate with commits, tags, branches, and submodules.
- `project()` constructs the consuming Cargo package or workspace that depends on those git repositories.
- `git2::Repository` and helper functions like `git::add`, `git::commit`, `git::tag`, and `add_submodule` are used extensively to manipulate repository state between Cargo runs.
- `cargo_test_support::git::cargo_uses_gitoxide()` lets the suite adapt expectations depending on whether the fetch backend is gitoxide or libgit2.
- `Project::cargo(...)`, `.process(...)`, `.rename_run(...)`, `.with_stderr_data(...)`, `.with_stdout_data(...)`, `.with_status(...)`, and `.env(...)` provide the command and assertion layer.
- Cached checkout/database directories under `paths::cargo_home().join("git/...")` are treated as observable integration data structures. Several tests glob those paths to ensure caches are created once, repaired after corruption, or cleaned after temp-file failures.
- Standard library concurrency/network APIs (`TcpListener`, `TcpStream`, `thread`, `Arc<AtomicBool>`) are used to simulate broken submodule fetches and transport behavior.

## Control Flow
The file is effectively a catalog of independent git scenarios, but the tests cluster into recurring flows.

The first cluster establishes basic dependency resolution. Early tests build crates from plain git URLs, named branches, tags, pull-request refs, nested-path manifests, SSH shorthand, and meta packages. These scenarios confirm that Cargo locks the dependency, compiles it once, and can execute the resulting binary.

A large middle cluster covers update and freshness behavior. `recompilation`, `update_with_shared_deps`, `two_deps_only_update_one`, `update_one_dep_in_repo_with_many_deps`, `switch_sources`, `git_repo_changing_no_rebuild`, and `git_with_force_push` all follow a similar pattern: fetch an initial revision, mutate the upstream repo, optionally commit or amend, run `cargo update`, then assert whether Cargo recompiles the dependency, preserves the old lock, or updates all packages sharing the same source. These tests collectively encode the interaction between `Cargo.lock`, git revision selection, and Cargo's cache reuse policy.

Another major cluster targets submodules and repository topology. `dep_with_submodule`, `dep_with_relative_submodule`, `dep_with_changed_submodule`, `dep_with_cached_submodule`, `different_user_relative_submodules`, and `dep_with_scp_like_submodule_url` verify submodule checkout, caching, relative URL resolution, source replacement after submodule retargeting, and error-reporting fidelity. Related tests around dirty submodules and packaging show that Cargo's VCS dirty-file detection descends into submodules and nested submodules.

The later sections focus on backend and recovery paths. `use_the_cli`, `git_with_cli_force`, and `git_fetch_cli_env_clean` test the external git CLI backend and environment sanitization; `fetch_downloads_with_git2_first_then_with_gitoxide_and_vice_versa` checks backend interoperability; `_corrupted_checkout` repairs interrupted or damaged checkouts; `cleans_temp_pack_files` removes libgit2 temp artifacts; and the public-network tests compare error messages from CLI fetches versus libgit2 fetches. Additional packaging/worktree tests validate non-master default branches, historical lockfile compatibility, worktrees whose original repo was renamed or made bare, and filesystem oddities like FIFOs.

## Dependencies
- `crate::prelude::*` provides the test framework.
- `cargo_test_support::git::{add_submodule, cargo_uses_gitoxide}` and `cargo_test_support::{basic_lib_manifest, basic_manifest, git, main_file, project, Project, sleep_ms, str, t}` provide nearly all repo and project fixture primitives.
- `cargo_test_support::paths` and `cargo_test_support::registry::Package` support cache inspection and mixed registry/git tests.
- `git2` is a direct dependency throughout the file for low-level repository manipulation beyond the convenience wrappers.
- Standard `std::fs`, `std::path::Path`, networking, atomics, and threading APIs are used to emulate transport failures, cache corruption, renamed repositories, and packaging edge cases.

## Integration Points
- This suite sits at the boundary between Cargo's resolver, source manager, `Cargo.lock`, VCS cache layout, and compilation pipeline.
- It exercises both git backends Cargo can use: the built-in/libgit2 path and the external CLI path, including configuration knobs like `[net] git-fetch-with-cli = true` and `-Zgitoxide=...`.
- Submodule tests integrate Cargo's git source acquisition with nested repository traversal and cache deduplication under `.cargo/git/db` and `.cargo/git/checkouts`.
- Packaging tests connect VCS status detection to `cargo package`, showing that Cargo consults git metadata rather than only the manifest tree.
- Worktree, renamed-repo, and bare-repo tests integrate Cargo's VCS inspection with nonstandard git repository layouts that affect package listing and local builds.

## Risks
- The file is extremely broad and long, so it doubles as executable specification for many unrelated git behaviors. Refactors to Cargo's source layer can trigger wide failures that are difficult to triage from this file alone.
- Many assertions depend on exact stderr wording, backend-specific fetch commands, or cache path shapes. Backend swaps or UX cleanup can create large snapshot churn.
- Tests using live process control, sockets, public network access, or platform-specific git behavior are inherently more brittle than pure local fixture tests.
- The suite relies on internal cache layout under `.cargo/git`, which is useful coverage but also a maintenance risk if cache implementation details change.

## Test/Build Signals
- Standard success signals are `[UPDATING] git repository`, `[LOCKING]`, `[CHECKING]`/`[COMPILING]`, and successful binary execution through `.process(...)` or `.rename_run(...)`.
- Update correctness is signaled by whether subsequent builds recompile a git dependency, by `cargo update` stderr showing revision changes, and by runtime output changing from one committed version to another.
- Cache and submodule behavior are checked structurally via `glob` counts, existence of repaired checkout files, and preservation of one shared submodule DB.
- Failure-path signals include specific status codes and diagnostic chains for malformed URLs, bad revspecs, broken manifests, failed submodule fetches, missing revisions, and CLI/libgit2 transport differences.
