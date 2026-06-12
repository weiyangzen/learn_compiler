# Research: sources/cargo/src/cargo/util/context/error.rs

## Purpose
This file defines `ConfigError`, the internal error type used during serde deserialization of Cargo config. It exists to attach source-location context (`Definition`) and key-path context to otherwise ordinary anyhow/serde errors.

## Important APIs/data structures
- `ConfigError { error, definition }`: wraps an `anyhow::Error` plus optional config source metadata.
- Constructors/helpers:
  - `new`
  - `expected`
  - `missing`
  - `is_missing_field`
  - `with_key_context`
  - `with_array_item_key_context`
- `MissingFieldError`: marker type used to distinguish absent fields from other failures.
- Implementations of `std::error::Error`, `Display`, `serde::de::Error`, and `From<anyhow::Error>`.

## Control flow
Deserialization code creates `ConfigError` for type mismatches and missing keys, then layers additional context as traversal unwinds. `Display` prints `error in <definition>: ...` when source metadata is available, which is why upstream callers can show both the failing key and where it came from.

## Dependencies
It depends on `ConfigValue`, `ConfigKey`, `Definition`, and `ArrayItemKeyPath`, plus `anyhow` and serde's `de::Error` trait.

## Integration points
`de.rs` uses this as its `Deserializer::Error` type, and `GlobalContext::get` converts it into public `CargoResult` failures. Array-item traversal specifically uses the array-path wrapper methods for messages TOML key paths cannot express.

## Risks
- Missing-field detection depends on a private downcast to `MissingFieldError`; changing construction patterns can break that control flow.
- Errors without `definition` lose location reporting and are less actionable.

## Test/build signals
There are no direct tests. The serde trait implementation and narrow responsibilities make this a foundational but low-surface-area utility.
