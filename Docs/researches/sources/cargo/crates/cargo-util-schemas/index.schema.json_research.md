# Research: sources/cargo/crates/cargo-util-schemas/index.schema.json

## Purpose
Defines a JSON Schema for a single Cargo registry index entry, including package metadata, dependencies, feature tables, checksum data, and schema-versioned extensions.

## Important APIs/Data Structures
- Root object title: `IndexPackage`.
- Required fields: `name`, `vers`, `deps`, `cksum`.
- Optional fields model registry evolution: `features`, `features2`, `yanked`, `links`, `rust_version`, `pubtime`, and `v`.
- `$defs.SemVer` captures semver syntax with a regex.
- `$defs.RegistryDependency` models each dependency entry with support for optional/default features, target, kind, registry URL, renamed package, public deps, artifact deps, bindep target, and `lib`.

## Control Flow
- Consumers validate each newline-delimited JSON object from a registry index against this schema.
- `v` acts as a schema-version discriminator, with comments documenting version 1 defaults, version 2 `features2`, and version 3 artifact-dependency fields.
- `features2` exists specifically to protect older Cargo versions from syntax they cannot parse.

## Dependencies
- Uses JSON Schema draft 2020-12 vocabulary and local `$defs` references.

## Integration Points
- Matches the index-line construction logic in [sources/cargo/crates/cargo-test-support/src/publish.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/publish.rs) and [sources/cargo/crates/cargo-test-support/src/registry.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/registry.rs).
- Intended to stay aligned with Cargo/crates.io index semantics and backward-compatibility rules.

## Risks
- Schema comments describe nuanced backward-compatibility behavior; edits that simplify the shape can accidentally break old Cargo clients.
- Several fields are typed as nullable for historical reasons, which increases permissiveness and may hide malformed producer behavior.

## Test/Build Signals
- The detailed descriptions and version notes are strong maintenance signals about how Cargo interprets index entries.
- Validation against this schema would quickly surface regressions in registry index serialization.
