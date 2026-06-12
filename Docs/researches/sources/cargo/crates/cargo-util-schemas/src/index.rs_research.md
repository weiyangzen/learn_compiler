# Research: sources/cargo/crates/cargo-util-schemas/src/index.rs
## Purpose
- Defines the JSON line schema Cargo uses for package entries in a registry index, including dependencies, features, checksums, MSRV, and publish time.

## Important APIs/data structures
- `IndexPackage<'a>` is the top-level borrowed/owned hybrid for one index entry line.
- `RegistryDependency<'a>` models dependency edges with optional rename, registry, visibility, artifact, and bindep fields.
- `parse_pubtime` and `format_pubtime` implement Cargo's restricted UTC timestamp format.
- `serde_pubtime` customizes `Option<jiff::Timestamp>` serialization and deserialization.

## Control flow
- Deserialization flows through `serde` derives for most fields, with `serde_pubtime` intercepting the optional publish-time field.
- `parse_pubtime` parses a timestamp with a fixed `"%Y-%m-%dT%H:%M:%SZ"` shape, then rejects non-padded strings by checking `len() == 20`.
- `format_pubtime` always emits the canonical padded UTC format.
- The schema version field `v` is passive here, but comments document how older Cargo versions should treat newer entry schemas.

## Dependencies
- Uses `semver::Version`, `jiff::Timestamp`, `serde`, and `Cow`/`BTreeMap` to minimize allocation while supporting serialization.
- Reuses `manifest::RustVersion` for `rust_version`.
- Optional schema generation depends on `schemars`.

## Integration points
- Consumed by registry readers/writers that stream one JSON object per package version.
- Connects manifest concepts to registry data through features, renamed dependencies, and `rust_version`.
- Schema-dump tests compare generated schema to `index.schema.json` when `unstable-schema` is enabled.

## Risks
- The comment documents multiple schema generations in the wild; callers must handle missing fields and version skew defensively.
- Timestamp parsing is intentionally strict and rejects alternate ISO8601 variants that humans may expect to work.
- Borrowed string fields improve efficiency but mean lifetime handling matters for consumers keeping parsed data around.

## Test/build signals
- Tests cover permissive JSON string escaping, schema snapshot generation under `unstable-schema`, and strict publish-time parsing/formatting rules.
- The file is heavily serialization-centric, so serde and schema-generation compatibility are the main build signals.
