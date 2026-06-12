# Research: sources/cargo/src/cargo/util/context/environment.rs

## Purpose
This file snapshots process environment variables for `GlobalContext` and provides consistent lookup behavior for both ordinary env access and Cargo's config-via-`CARGO_*` env support.

## Important APIs/data structures
- `Env`: stores the raw `HashMap<OsString, OsString>` snapshot plus two derived indexes.
- `make_case_insensitive_and_normalized_env`: builds:
  - `case_insensitive_env` for Windows-style case-insensitive lookups.
  - `normalized_env` for warnings about badly formatted Cargo config env keys.
- Accessors: `new`, `from_map`, `iter_str`, `keys_str`, `get_env_os`, `get_env`, `get_str`, `contains_key`, and `get_normalized`.

## Control flow
Construction snapshots the current process env and precomputes normalized indexes. Runtime lookups either query exact keys or, on Windows, retry through the uppercase index. Cargo-internal typed config env access uses `get_str` and `contains_key`, while user-facing warnings about wrong key case come from `get_normalized`.

## Dependencies
It uses only standard collections and OS string types plus `anyhow`/`CargoResult` for unicode and missing-variable errors.

## Integration points
`GlobalContext` owns one `Env` snapshot and routes `get_env`, `get_env_os`, `has_key`, config-env parsing, and case-mismatch warnings through it. Tests and debugging can inject synthetic env state through `from_map`.

## Risks
- `normalized_env` intentionally ignores non-UTF-8 keys and values, so config-env diagnostics do not cover those cases.
- `get_str` is intentionally case-sensitive even on Windows for compatibility reasons; callers must not use it outside Cargo's config-env path.
- Unicode uppercasing may not exactly match platform-specific env normalization.

## Test/build signals
No unit tests appear here. The file is small, deterministic, and heavily constrained by doc comments explaining intended call boundaries.
