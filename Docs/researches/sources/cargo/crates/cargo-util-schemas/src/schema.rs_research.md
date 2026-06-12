# Research: sources/cargo/crates/cargo-util-schemas/src/schema.rs
## Purpose
- Supplies a schema-generation shim that lets TOML values participate in `schemars` output even though raw `toml::Value` does not map cleanly to JSON Schema.

## Important APIs/data structures
- `TomlValueWrapper(pub TomlValue)` is a newtype around `toml::Value`.
- Custom `JsonSchema` implementation sets the schema name to `TomlValue` and delegates the actual schema shape to `serde_json::Value`.

## Control flow
- There is no runtime business logic; the key behavior is in `json_schema`, which asks the generator for a `serde_json::Value` subschema.
- The inline comment documents the intentional approximation: this is both more and less permissive than true TOML values.

## Dependencies
- Uses `schemars::JsonSchema`, `serde::{Serialize, Deserialize}`, and `toml::Value`.

## Integration points
- Referenced by manifest types behind the `unstable-schema` feature for fields like arbitrary package/workspace metadata.
- Prevents schema generation from failing on free-form TOML subtrees.

## Risks
- JSON Schema for `serde_json::Value` is only an approximation of TOML's richer data model, so generated schemas can over- or under-accept values.
- This module exists only for schema generation paths, so drift can go unnoticed if `unstable-schema` is rarely exercised.

## Test/build signals
- No direct tests in this file.
- Its behavior is indirectly validated by manifest schema snapshot tests that include metadata-like fields.
