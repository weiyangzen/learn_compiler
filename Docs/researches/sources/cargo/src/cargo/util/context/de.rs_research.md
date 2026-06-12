# Research: sources/cargo/src/cargo/util/context/de.rs

## Purpose
This file implements Cargo's custom serde deserializer for configuration retrieval. It bridges `GlobalContext` and `ConfigValue` into arbitrary `Deserialize` targets while preserving Cargo-specific semantics such as env/file precedence, list merging, unused-key warnings, and source-aware error messages.

## Important APIs/data structures
- `Deserializer<'gctx>`: main serde `Deserializer` used by `GlobalContext::get`.
- `ConfigMapAccess` and `ConfigSeqAccess`: serde map/sequence adapters for config tables and arrays.
- `ValueSource` and `ValueDeserializer`: special protocol for deserializing `Value<T>` with definition metadata.
- `ArrayItemDeserializer`, `ArrayItemSeqAccess`, `ArrayItemMapAccess`: handle nested values inside arrays where there is no direct TOML key path.
- `Tuple2Deserializer`: injects `(discriminant, string)` tuples used by `Definition` deserialization.

## Control flow
`GlobalContext::get` constructs `Deserializer` with a `ConfigKey`. Primitive `deserialize_*` methods fetch typed values from `GlobalContext`; `deserialize_any` dispatches from raw `ConfigValue` shape; `deserialize_struct` either enters ordinary struct traversal or the private `Value<T>` protocol. Map access gathers keys from config tables and advanced env prefixes, warns about unknown struct fields, and recursively pushes/pops `ConfigKey` segments. Sequence access merges list items from files and env, then wraps each element with array-item-specific path tracking for richer errors.

## Dependencies
It relies on `GlobalContext`, `ConfigKey`, `ConfigError`, `ConfigValue`, `Definition`, `Value`, and array-path helpers from neighboring config modules, plus serde's low-level `Deserializer`, `MapAccess`, `SeqAccess`, and `IntoDeserializer`.

## Integration points
This is the core of `GlobalContext::get<T>()`. All schema types in `schema.rs`, target config loading, path wrappers, and `Value<T>`-based source-aware config fields depend on these adapters behaving like standard serde while honoring Cargo precedence rules.

## Risks
- Env-prefix ambiguity is handled heuristically; keys sharing dash/underscore prefixes can still create unsupported cases.
- `Value<T>` support depends on a private field-name protocol shared with `value.rs`; any change must stay synchronized.
- Array-item deserialization clones nested `ConfigValue`s and reconstructs error paths manually, so bugs here can quietly degrade diagnostics.

## Test/build signals
There are no direct tests in this file. Reliability signals come from explicit error-context wrapping, unused-key warnings, and the fact that most typed config loading routes through this implementation.
