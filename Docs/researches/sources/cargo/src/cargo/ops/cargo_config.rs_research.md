# Research: sources/cargo/src/cargo/ops/cargo_config.rs

## Purpose
This module implements `cargo config get`. It reads Cargo configuration values, supports merged and unmerged views, and renders output as TOML, JSON, or raw JSON value forms with optional origin reporting.

## Important APIs/Data Structures
- `ConfigFormat` is the output-format enum with `Toml`, `Json`, and `JsonValue` variants plus CLI parsing helpers.
- `GetOptions<'a>` captures the requested key, output format, whether to show origins, and whether values should be merged.
- `get(gctx, opts)` is the entry point that validates format combinations, fetches configuration values, and dispatches to rendering helpers.
- Rendering helpers are `print_toml`, `print_toml_env`, `print_json_env`, `print_json`, and `print_toml_unmerged`.
- The module operates on `ConfigKey`, `ConfigValue` (`CV`), and `Definition` from Cargo's config/context system.

## Control Flow
`get` first validates option combinations. `--show-origin` is only allowed with TOML output, and unmerged output is also TOML-only. It parses the requested key into a `ConfigKey`, defaulting to the root key when none is supplied.

In merged mode, it asks `GlobalContext` for the merged config value including environment overlays. Missing keys become an error. The output path then depends on `ConfigFormat`: TOML uses `print_toml`, `json` emits a nested object keyed by the selected config path, and `json-value` emits only the value. If the selected value is a table, `maybe_env` also scans matching environment variables and prints them either as TOML comments or stderr notes.

In unmerged mode, `print_toml_unmerged` displays multiple layers separately. It first trims CLI args-as-table to the requested key path, then prints matching environment variables, then loads all unmerged config sources and trims each to the same key before printing. The helper `trim_cv` destructively filters a `ConfigValue` tree down to the requested path and errors if the path expects a table but finds a scalar.

`print_toml` recursively walks `ConfigValue` trees. Scalars print as `key = value`, lists can show per-element origins when `show_origin` is enabled, and tables recursively flatten into dotted keys. `print_json` mirrors the same data in JSON form through a recursive `cv_to_json` helper.

## Dependencies
- Built on Cargo's configuration context APIs: `GlobalContext`, `ConfigKey`, `ConfigValue`, `Definition`, and CLI-args-as-table support.
- Uses `toml_edit` for TOML value formatting and `serde_json` for JSON emission.
- Uses `shell_escape` for safe display of environment-variable values in comments/notes.

## Integration Points
- This module is a thin CLI-facing layer over Cargo's config loader; it does not load config files itself.
- It exposes merged/unmerged config state, CLI argument overlays, and environment influence, making it a diagnostic/introspection tool for the broader Cargo config system.

## Risks
- Output semantics intentionally differ by format. JSON cannot show origins or unmerged layers, so callers relying on provenance must use TOML.
- `print_toml_unmerged` mutates filtered `ConfigValue` trees while descending. That is fine for temporary values but means the helper is tightly coupled to owning/cloned config data.
- The environment-variable sections include some values that are special-cased rather than formal config aliases, which the file itself documents as slightly confusing.

## Test/Build Signals
- The main observable signals are format-validation errors, missing-key errors, origin comments, environment-variable notes, and stable JSON/TOML rendering.
- Because the logic is mostly pure formatting over `ConfigValue`, deterministic output snapshots are natural tests.
- No inline tests are present here; confidence likely comes from command-level tests covering merged/unmerged output and format restrictions.
