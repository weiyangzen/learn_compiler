# Research: sources/cargo/tests/testsuite/config_include.rs

**Purpose**

This file covers Cargo's `include` config field, which lets one config file pull in other TOML config files. It verifies merge order, relative-path resolution, cycle detection, alternate include syntaxes, optional includes, CLI-provided includes, and the interaction between included files and `env.relative = true` path resolution.

**Important APIs/Data Structures**

- Uses `GlobalContextBuilder`, `assert_error`, `write_config_at`, and `write_config_toml` from `super::config`.
- The `include` field is exercised in three forms: plain string list, inline-table list with `{ path, optional }`, and `[[include]]` array-of-tables.
- Assertions frequently decode scalar config via `gctx.get::<i32>(...)` and environment-path data via `gctx.env_config()`.

**Control Flow**

The suite begins with successful include stacking and precedence rules, then proves merge order for nested includes is left-to-right and bottom-to-top while relative paths are resolved from the including file. It next covers failure modes: missing files, wrong extensions, cycles, invalid field formats, merge conflicts, missing required `path`, and reserved glob/template syntax. The last block tests subtle `env.relative` behavior, showing that included files resolve their relative env paths from their own directories and that nearer configs override included ones.

**Dependencies**

- Test harness prelude.
- Shared config helpers from `config.rs`.
- `assert_e2e` and `str` snapshot helpers.

**Integration Points**

- Exercises Cargo's config loader recursion and merge engine.
- Interacts with `--config include=[...]` so CLI-sourced includes participate in normal precedence.
- Validates that included config files can define environment configuration consumed by later build steps.

**Risks**

- Recursive include semantics are easy to break during loader refactors, especially relative-path handling and cycle detection.
- Optional includes deliberately hide missing-file errors, so precedence bugs can silently change the final config graph.
- The env-relative-path tests encode a bugfix for include-origin tracking; losing source-path provenance would regress these cases.

**Test/Build Signals**

- Positive signals are merged scalar values and resolved env paths matching root-relative snapshots.
- Negative signals are layered `could not load Cargo configuration` errors that name the including file chain.
- CLI include failures use distinct top-level wording (`failed to load --config include`), which this suite treats as a stable contract.
