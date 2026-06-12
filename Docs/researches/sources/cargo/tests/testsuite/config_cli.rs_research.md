# Research: sources/cargo/tests/testsuite/config_cli.rs

**Purpose**

This file specifically tests Cargo's `--config` CLI option. It focuses on precedence relative to files and env vars, merge semantics for primitives/arrays/tables, strict parsing of dotted-key expressions, rejection of dangerous or unsupported values, and persistence of CLI config across root reloads.

**Important APIs/Data Structures**

- It imports `GlobalContextBuilder`, `assert_error`, `read_output`, `write_config_at`, and `write_config_toml` from `super::config`, so this suite depends on the helper layer defined in `config.rs`.
- `GlobalContextBuilder::config_arg(...)` is the core API under test.
- Assertions use plain typed `gctx.get(...)`, `StringList`, `HashMap`, and exact error/warning snapshots.

**Control Flow**

The file starts with successful merge cases: basic key setting, CLI-over-file/env priority, repeated primitive overrides, array append behavior, and table merging. It then shifts into validation failures: malformed dotted-key syntax, multi-value input, comments, inline tables, array-of-tables, unsupported TOML datetimes, merge conflicts across repeated CLI args, and security-sensitive keys like `registry.token` and `secret-key`. The final case distinguishes an actual config path from a malformed dotted-key token.

**Dependencies**

- Test harness prelude.
- Shared config helpers from `super::config`.
- `cargo_test_support::{paths, str}` plus `assert_e2e`.
- `std::collections::HashMap` and `std::fs`.

**Integration Points**

- Verifies how CLI config overlays compose with file-based config and env-derived config in `GlobalContext`.
- Ensures CLI-origin definitions still participate in unused-key warnings and root reloading.
- Enforces security boundaries by prohibiting secrets from being injected with `--config`.

**Risks**

- The dotted-key parser is intentionally strict; relaxing TOML acceptance could break current guarantees around merge clarity and command-line safety.
- Because CLI arrays append while some list-like registry settings do not merge, inconsistency across config types is an ongoing maintenance risk.
- Error-path coverage is broad and snapshot-heavy, so parser refactors can create noisy churn.

**Test/Build Signals**

- Successful cases assert final merged values after combining file, env, and CLI sources.
- Failure cases compare exact diagnostics such as "was not a TOML dotted key expression", merge-failure chains, and security-specific rejection messages.
- `unused_key` validates that CLI-only config still emits a warning through captured shell output.
