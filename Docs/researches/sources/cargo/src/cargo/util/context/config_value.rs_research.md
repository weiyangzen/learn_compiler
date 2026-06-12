# Research: sources/cargo/src/cargo/util/context/config_value.rs

## Purpose
This file defines `ConfigValue`, Cargo's internal typed representation of config data after TOML parsing and before serde-based deserialization into schema types. Its main job is to preserve both value shape and `Definition` source metadata so precedence, merging, and diagnostics can work across config files, env vars, and CLI config.

## Important APIs/data structures
- `ConfigValue`: enum over integer, string, list, table, and boolean, each carrying a `Definition`.
- `ConfigValue::from_toml` and `from_toml_inner`: convert `toml::Value` trees into `ConfigValue` while accumulating detailed key/index context for parse errors.
- `ConfigValue::merge` and `merge_helper`: merge two config trees with source-priority rules.
- Accessors like `i64`, `string`, `table`, `table_mut`, `string_list`, `boolean`, `definition`, and `desc`.
- `NON_MERGEABLE_LISTS` and `is_nonmergeable_list`: special-case list keys whose higher-priority source should replace instead of append.

## Control flow
Parsing starts in `from_toml`, which delegates recursively and backfills path context on failure. Merging descends recursively through tables, appends or replaces lists depending on key pattern and priority, rejects table/scalar shape mismatches, and otherwise swaps in the higher-priority scalar.

## Dependencies
It depends on `ConfigKey`, `Definition`, and `key::KeyOrIdx` from the same config subsystem, plus `toml`, `anyhow`, and `CargoResult`.

## Integration points
`GlobalContext` stores loaded config as `HashMap<String, ConfigValue>`, `de.rs` later deserializes these values into user-facing config structs, and credential persistence converts values back through `into_toml`.

## Risks
- `NON_MERGEABLE_LISTS` is policy encoded as string patterns; new path-like list keys must be added manually or merging semantics become wrong.
- Table/scalar mismatches are hard errors during merge, so shape drift across layered config sources is user-visible.
- List merge ordering affects fingerprinting, so changes here can alter rebuild behavior.

## Test/build signals
There are no unit tests in this file. Build confidence comes from strict type-specific accessors, contextual error generation, and direct use by `GlobalContext` load/merge paths.
