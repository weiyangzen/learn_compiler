# Research: sources/cargo/src/cargo/util/context/key.rs

## Purpose
This file models Cargo config keys as a mutable path object that simultaneously tracks TOML dotted-key form and corresponding `CARGO_*` environment-variable form.

## Important APIs/data structures
- `ConfigKey`: stores the current env key string plus a stack of pushed path parts and truncation offsets.
- Key operations: `new`, `from_str`, `push`, `push_sensitive`, `pop`, `as_env_key`, `parts`, `is_root`, and `matches`.
- `KeyOrIdx`: tagged key-or-array-index path segment.
- `ArrayItemKeyPath`: extends a base `ConfigKey` with reverse-pushed nested array paths for error reporting.
- `escape_key_part`: quotes TOML key parts containing characters outside the simple identifier set.

## Control flow
Most callers build a `ConfigKey` incrementally while descending config structures. `push` normalizes env segments to uppercase with `-` converted to `_`; `push_sensitive` preserves raw casing for advanced env cases. Array-item errors accumulate extra `KeyOrIdx` segments and format them in reverse to produce paths like `array[3].foo[1]`.

## Dependencies
Only standard formatting/borrowing helpers and `toml::Value` for quoting behavior are used.

## Integration points
`GlobalContext`, `de.rs`, `config_value.rs`, and env lookup all use `ConfigKey` as the canonical path type. Pattern matching in `ConfigValue::is_nonmergeable_list` also depends on `matches`.

## Risks
- Prefix matching between TOML keys and env names relies on the same dash/underscore normalization used elsewhere; inconsistencies would break env lookup.
- `pop` assumes balanced push/pop usage and will panic if misused.

## Test/build signals
The file includes a unit test for `ArrayItemKeyPath` display formatting, which is important because nested-array diagnostics are built on this formatter.
