# Research: sources/cargo/tests/testsuite/workspaces.rs

## Purpose
This file is Cargo's broad workspace behavior regression suite. It covers workspace root discovery, explicit and inferred membership, default members, virtual workspaces, path dependencies, exclusion and glob rules, lockfile ownership, command targeting, nested workspaces, diagnostics, and several command-specific workspace interactions.

## Important APIs/Data Structures
- `project()`, `ProjectBuilder`, `Project`, and `project_in_home()` create synthetic multi-crate directory layouts.
- `basic_manifest`, `basic_lib_manifest`, and direct `Cargo.toml` strings define workspace topologies and malformed edge cases.
- `Package` and `git` publish registry and git dependencies to ensure workspace behavior is tested with real dependency resolution.
- Assertions combine filesystem checks, `with_stderr_data`, `with_stdout_data`, and `with_status` to validate both behavior and diagnostics.
- Utility imports like `paths`, `sleep_ms`, and `env` support path-sensitive and timing-sensitive workspace cases.

## Control Flow
- Early tests establish the core model: explicit versus inferred workspaces, default-members behavior, root-versus-member builds, path-dependency membership, and shared root lockfiles.
- The middle of the file focuses on invalid topology detection: wrong parent pointers, cycles, wrong inferred roots, dangling members, invalid member declarations, empty workspaces, nested workspace confusion, and manifest-path errors.
- Another large group covers command semantics in workspaces: `build`, `check`, `fetch`, `new`, `test`, `generate-lockfile`, package selection, primary package environment variables, and feature handling when multiple members share dependencies.
- Later tests concentrate on include/exclude and glob semantics, Cargo home recursion boundaries, relative path handling, and warnings/errors tied to workspace-level config like `workspace.metadata`, `workspace.dependencies`, or rustc wrappers.

## Dependencies
- Depends on the testsuite prelude and a wide slice of `cargo_test_support`.
- Indirectly exercises `src/cargo/core/workspace.rs`, `src/cargo/util/workspace.rs`, manifest loading, path normalization, package selection, lockfile generation, and several CLI commands.
- Uses registry and git helpers because workspace rules often change which crates are resolved, fetched, or built.

## Integration Points
- This is the main integration net for Cargo workspace discovery and command targeting, so refactors in root-finding, member expansion, globbing, or package selection are likely to fail here first.
- It bridges manifest interpretation with downstream effects in lockfile placement, artifact generation, dependency sharing, and command-line diagnostics.
- The `cargo new` and nested-workspace cases make it relevant not just to build logic but also to project scaffolding and developer ergonomics.

## Risks
- The file is nearly a specification in executable form; small changes in diagnostics, path rendering, or inferred-member logic can cascade into many failures.
- Workspace behavior is path-sensitive and platform-sensitive, so relative-path and root-search changes are particularly risky.
- Because the suite spans many commands, a fix in one area can accidentally regress another through shared workspace initialization code.

## Test/Build Signals
- Signals include binary presence checks, single shared `Cargo.lock` expectations, exact stderr/stdout for diagnostics, and status `101` for invalid workspace configurations.
- Many tests assert the precise member selected by `check` or `build`, which is critical for default-members and `--manifest-path` semantics.
- The breadth of scenarios makes this file a high-value smoke test for workspace-related Cargo changes even when no dedicated unit tests are added elsewhere.
