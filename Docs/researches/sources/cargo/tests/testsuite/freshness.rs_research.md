# Research: sources/cargo/tests/testsuite/freshness.rs

## Purpose

This file is Cargo's large fingerprinting and rebuild-detection regression suite. It checks when targets should be considered fresh versus dirty across source edits, dependency changes, feature/profile variation, target-directory reuse, environment-variable changes, build-script behavior, vendoring, timestamp anomalies, linking interruption, symlinked paths, and configuration mutations. The goal is to keep incremental reuse correct without missing required recompiles.

## Important APIs/data structures

- `#[cargo_test]`: declares each scenario as a Cargo integration test.
- `project()`: creates single-package and multi-package fixtures, often with path dependencies, workspaces, build scripts, proc macros, tests, and custom `.cargo/config.toml`.
- `p.cargo("...")`: drives `build`, `check`, `test`, `run`, `rustc`, `clean`, and `vendor` subcommands while asserting freshness markers such as `[FRESH]`, `[DIRTY]`, `[COMPILING]`, and `[RUNNING]`.
- File and time helpers:
  - `sleep_ms`
  - `move_into_the_past()`
  - `move_into_the_future()`
  - `change_file(...)`
  - `rename_run(...)`
  - `bin(...)`
  - `target_debug_dir()`
- Standard library facilities for specialized race/timing tests:
  - `TcpListener`, `thread`, `Stdio`
  - `OpenOptions`, `Write`
  - `SystemTime`
  - `Path`, `PathBuf`
- `filetime::FileTime`: manipulates mtimes to test coarse timestamp filesystems, `mtime-on-use`, docker-style zeroed nanoseconds, and cache-cleaner behavior.
- `fingerprint_cleaner(dir, timestamp)`: a local helper that deletes stale fingerprint directories under `.fingerprint` to model external garbage collection without forcing rebuilds for recently used fingerprints.
- `super::death::ctrl_c`: simulates interrupting Cargo during linking.
- Registry publishing helpers via `Package` for registry/path/source checksum scenarios.

There are no domain-specific structs beyond helper functions; the operative "data model" is Cargo's fingerprint state expressed through source trees, environment variables, mtimes, and expected stderr freshness annotations.

## Control flow

Each test constructs a fixture, performs one or more builds to establish cached fingerprints, perturbs exactly one input dimension, and then checks whether Cargo reports the correct freshness state.

The scenarios fall into recurring groups:

- Direct source and dependency invalidation:
  - `modifying_and_moving`, `modify_only_some_files`, `rebuild_sub_package_then_while_package`, `rebuild_tests_if_lib_changes`, `bust_patched_dep`, `rebuild_on_mid_build_file_modification`.
- Feature/profile/target cache partitioning:
  - `changing_lib_features_caches_targets`, `changing_profiles_caches_targets`, `changing_bin_paths_common_target_features_caches_targets`, `changing_bin_features_caches_targets`, `reuse_panic_build_dep_test`, `reuse_panic_pm`.
- Shared-target reuse and workspace behavior:
  - `same_build_dir_cached_packages`, `reuse_workspace_lib`, `reuse_shared_build_dep`, `dont_rebuild_based_on_plugins`.
- Timestamp and mtime edge cases:
  - `no_rebuild_if_build_artifacts_move_backwards_in_time`, `rebuild_if_build_artifacts_move_forward_in_time`, `update_dependency_mtime_does_not_rebuild`, `fingerprint_cleaner_does_not_rebuild`, `simulated_docker_deps_stay_cached`, `lld_is_fresh`.
- Environment/config invalidation:
  - `rebuild_if_environment_changes`, `metadata_change_invalidates`, `env_in_code_causes_rebuild`, `cargo_env_changes`, `changing_linker`, `changing_rustflags_is_cached`, `changing_rustc_extra_flags_is_cached`, `edition_change_invalidates`.
- Source-root/path/source-verification handling:
  - `no_rebuild_when_rename_dir`, `rename_with_path_deps`, `move_target_directory_with_path_deps`, `verify_source_before_recompile`, `skip_mtime_check_in_selected_cargo_home_subdirs`, `use_mtime_cache_in_cargo_home`, `symlink_to_package`.
- Build-script correctness:
  - `rerun_if_changed_in_dep`, `script_fails_stay_dirty`, `dirty_both_lib_and_test`, `incremental_build_script_execution_got_new_mtime_and_cargo_check`, `env_build_script_no_rebuild`.
- Interruption/recovery:
  - `linking_interrupted` ensures an interrupted link step does not leave test artifacts incorrectly marked fresh.

The dominant assertion style is:

1. establish clean baseline build
2. perturb one input
3. rerun with `-v` when needed
4. assert the exact `[DIRTY]` reason or `[FRESH]` reuse path.

## Dependencies

- Cargo test harness utilities from `crate::prelude::*` and `cargo_test_support`.
- Registry publishing via `cargo_test_support::registry::Package`.
- Filesystem and timestamp manipulation from `std::fs` and `filetime`.
- Network/thread primitives for tests that coordinate concurrent file mutations or linker interruptions.
- Helper modules:
  - `super::death` for sending Ctrl-C
  - `paths`, `rustc_host`, `rustc_host_env`, `is_coarse_mtime` from `cargo_test_support`.
- External behavior from rustc, linker selection, vendoring checksums, build scripts, proc macros, and Cargo fingerprint persistence.

## Integration points

- Cargo fingerprint database and freshness reasoning.
- Rustc invocation caching across features, profiles, panic strategy, linker configuration, and environment-sensitive code.
- Build-script dependency tracking through `rerun-if-changed`, `rerun-if-env-changed`, generated link directives, and old-style fallback behavior.
- Workspace/path/registry dependency resolution and shared target directories.
- Source verification for vendored or checksummed dependencies.
- `CARGO_HOME` special handling, including subdirectories where mtime checking is intentionally suppressed.
- OS/filesystem behavior around timestamp granularity, path renames, symlinks, and interrupted processes.

This file is one of the main integration contracts between Cargo's fingerprint engine and the real-world filesystem/process environment it operates in.

## Risks

- Extremely high platform sensitivity: many tests depend on mtimes, linker behavior, path formatting, or filesystem timestamp resolution and therefore need guards like `is_coarse_mtime`, platform `cfg`, or loose matching.
- Large surface area: a single change in fingerprint semantics can cascade across dozens of scenarios, making failures noisy and hard to localize.
- Snapshot fragility: assertions often encode exact `[DIRTY]` reasons, which are valuable but tightly couple tests to user-facing diagnostic text.
- Intentional known gaps: `symlink_to_package` explicitly documents a current bug where changing the symlink target does not rebuild.
- Timing races: tests with threads, sockets, interrupts, and mid-build modifications can become flaky if scheduling assumptions drift.
- Mixed semantics around cache partitioning: some cases intentionally preserve freshness despite file changes in protected sources or ignored source trees, so weakening those guards can either create unnecessary rebuilds or correctness holes.

## Test/build signals

- Fresh reuse is signaled by `[FRESH] ...` or a bare `[FINISHED]` with no compilation.
- Required invalidation is signaled by `[DIRTY] <crate>: <reason>` followed by `[COMPILING]` or `[CHECKING]` and the underlying `rustc`/build-script command.
- Correct cache separation is often proven by alternating builds with different features, profiles, or target settings and observing when only top-level crates rebuild.
- Build-script tests rely on rerun/non-rerun behavior plus downstream executable/test success.
- Source-verification tests expect Cargo to refuse rebuilds with checksum mismatches instead of silently recompiling modified vendored sources.
- Several tests validate not just compilation but runtime artifacts through `run`, renamed executables, or test execution output, confirming that the selected cached artifact matches the intended configuration.
