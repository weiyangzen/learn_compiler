# Research: sources/cargo/src/cargo/util/context/mod.rs

## Purpose
This is Cargo's central configuration subsystem. It owns process-global config state in `GlobalContext`, discovers and parses config files, merges file/env/CLI layers by precedence, exposes typed retrieval through serde, caches derived config sections, resolves tool paths, manages credential file persistence, and provides related cache-lock/network helpers used across Cargo.

## Important APIs/data structures
- `GlobalContext`: the main state holder for shell I/O, cwd/home, parsed config trees, env snapshot, credential cache, registry cache, HTTP handles, build/net/http schema caches, target config caches, and package-cache locks.
- Typed retrieval surface:
  - `get<T>`
  - `get_string`
  - `target_cfgs`
  - `build_config`
  - `net_config`
  - `http_config`
  - `env_config`
- Loading/merge machinery:
  - `load_values`, `load_values_from`, `load_file`, `_load_file`
  - `load_includes`, `include_paths`, `cli_args_as_table`, `merge_cli_args`
  - `get_cv`, `get_cv_with_env`, `get_env_list`
- Persistence/helper APIs:
  - `save_credentials`
  - `cargo_exe`, `rustdoc`, `load_global_rustc`
  - package-cache lock and global-cache-tracker accessors.
- Supporting types/macros: `CredentialCacheValue`, `ConfigInclude`, `StringList`, shell print macros, `Tool`.

## Control flow
Initialization captures environment and baseline flags but delays file loading. On demand, config discovery walks ancestor `.cargo/config` or `.cargo/config.toml` files plus Cargo home, parses each file into `ConfigValue`, recursively resolves `include` entries, and merges layers in discovery order. CLI `--config` arguments are parsed either as files or restricted dotted-key TOML expressions and force-merged on top. Typed callers use `get<T>`, which hands key resolution to `de.rs`; raw retrieval (`get_cv_with_env`) handles env precedence and list-merging rules first. Separate lazy caches store parsed `[http]`, `[net]`, `[build]`, `[env]`, `[target]`, and credential data so repeated lookups avoid reparsing.

## Dependencies
This module ties together nearly every local config submodule plus crate-level facilities for shell output, registry/source IDs, cache locking, network HTTP clients, rustc/rustdoc discovery, credential secrets, workspace config, and TOML editing/parsing.

## Integration points
Almost every Cargo subsystem depends on `GlobalContext`. Build planning consumes build/target config, network code consumes HTTP and net settings, credential providers read and write through the credentials helpers, cache maintenance uses package-cache locking and global cache tracking, and CLI/UI code uses shell/state methods.

## Risks
- This file centralizes many policies, so precedence or merge changes can ripple widely across Cargo behavior.
- Include handling, CLI dotted-key parsing, and credential writes all manipulate user config files directly; mistakes here become destructive or security-sensitive.
- Env/config ambiguity for prefix-sharing keys is partially mitigated but still a structural limitation documented in the module.
- Lazy caches mean reload behavior must stay coordinated with mutable operations like `reload_rooted_at`, `set_env`, and credential writes.

## Test/build signals
The file includes tests for curl multiplexing disablement and `GlobalContext: Sync`. Additional reliability signals come from explicit validation checks, detailed context on parse/merge failures, permission hardening on credential writes, and extensive use of typed schema caches rather than ad hoc map access.
