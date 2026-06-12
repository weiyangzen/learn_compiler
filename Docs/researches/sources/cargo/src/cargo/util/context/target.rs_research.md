# Research: sources/cargo/src/cargo/util/context/target.rs

## Purpose
This file loads and normalizes target-specific and host-specific Cargo config, including target runners, linker settings, rust flags, and build-script override outputs under `[target]` and `[host]`.

## Important APIs/data structures
- `TargetCfgConfig`: deserializable subset for `[target.'cfg(...)']` tables.
- `TargetConfig`: normalized runtime structure for a concrete target triple or host table.
- Loaders:
  - `load_target_cfgs`
  - `get_target_applies_to_host`
  - `load_host_triple`
  - `load_target_triple`
  - internal `load_config_table`
- Override parsing helpers:
  - `parse_links_overrides`
  - `extra_link_args`.

## Control flow
`load_target_cfgs` deserializes the whole `[target]` table, filters `cfg(...)` entries, validates cfg syntax with `cargo_platform`, warns on unused fields, and returns sorted entries. Concrete triple/host loaders fetch each field individually through `GlobalContext::get` so env variables still work. For build-script override tables, `parse_links_overrides` walks arbitrary per-library subtables in deterministic key order and converts them into `BuildOutput` fields such as library paths, links, cfgs, env vars, and linker args.

## Dependencies
It depends on `GlobalContext`, config wrapper types (`ConfigKey`, `ConfigRelativePath`, `PathAndArgs`, `StringList`, `Value` aliases), compiler-side types (`BuildOutput`, `LibraryPath`, `LinkArgTarget`), plus collections and `cargo_platform`.

## Integration points
Build planning and command execution consume `TargetConfig` for per-target tools and flags. Build-script override data feeds compilation without running package build scripts when `links` metadata is configured.

## Risks
- `cfg(...)` tables deliberately do not support env variables because Cargo must enumerate them generically.
- Override parsing rejects unsupported build-script keys; expanding build-script semantics requires explicit support here.
- Deterministic ordering matters for fingerprinting, so any change to sorting behavior can cause rebuild churn.

## Test/build signals
There are no unit tests in this file. The code emphasizes deterministic ordering and warning emission, which are strong signals that reproducibility and diagnostics are core design constraints.
