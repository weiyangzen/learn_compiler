# Research: sources/cargo/src/cargo/util/context/value.rs

## Purpose
This file defines `Value<T>`, Cargo's wrapper for deserialized config values that preserves where a value came from. It also defines `Definition`, the source-precedence model used across the config system.

## Important APIs/data structures
- `Value<T> { val, definition }`: generic typed config value plus source metadata.
- `OptValue<T>`: alias for `Option<Value<T>>`.
- `Definition`: `BuiltIn`, `Path`, `Environment`, or `Cli`.
- Priority and path helpers:
  - `Definition::root`
  - `Definition::is_higher_priority`
  - `Ord`/`PartialOrd` and `Display`.
- Custom serde protocol constants: `NAME`, `FIELDS`, `VALUE_FIELD`, `DEFINITION_FIELD`.
- Custom `Deserialize` implementations for `Value<T>` and `Definition`.

## Control flow
`Value<T>::deserialize` asks serde for a private struct with magic field names. Cargo's custom deserializer in `de.rs` recognizes that request and supplies both the underlying value and a serialized form of `Definition`. `Definition::deserialize` reconstructs the enum from a `(u32, String)` tuple protocol shared with `ValueDeserializer`.

## Dependencies
It uses serde `de`, standard ordering/path/formatting utilities, and pairs tightly with `de.rs`.

## Integration points
Schema types use `Value<T>` when callers need source-aware diagnostics or relative path resolution. `Definition` is also embedded directly in `ConfigValue`, merge logic, credential writes, and path resolution.

## Risks
- The magic-name protocol is private and brittle: `value.rs` and `de.rs` must evolve together.
- `Definition::root` assumes config files live under `.cargo/<file>` and climbs two parents; changes to file layout assumptions would affect all relative path handling.

## Test/build signals
No tests are present here. The dense module docs explicitly describe the serialization contract, which is important because compile-time types alone do not explain the custom serde handshake.
