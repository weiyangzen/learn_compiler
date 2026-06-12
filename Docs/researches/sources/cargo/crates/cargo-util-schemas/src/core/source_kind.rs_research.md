# Research: sources/cargo/crates/cargo-util-schemas/src/core/source_kind.rs
## Purpose
- Defines the canonical enum space for Cargo source kinds and git references, with stable ordering and hashing behavior.

## Important APIs/data structures
- `SourceKind` distinguishes `Git(GitReference)`, `Path`, `Registry`, `SparseRegistry`, `LocalRegistry`, and `Directory`.
- `GitReference` models `Tag`, `Branch`, `Rev`, and `DefaultBranch`.
- `protocol` maps kinds back to lockfile/package-ID protocol prefixes.
- `GitReference::from_query` and `pretty_ref` parse and format git reference query parameters.

## Control flow
- `Hash` is manually implemented so only the enum discriminant and git payload participate, making hash stability explicit.
- `Ord` is also manual to preserve serialized lockfile ordering across Cargo versions; non-git kinds have a fixed global precedence and git kinds compare by `GitReference`.
- `from_query` walks URL query pairs and lets later recognized keys override earlier defaults, ending with `DefaultBranch` if nothing matches.
- `PrettyRef` formats a query fragment, optionally URL-encoding the reference value.

## Dependencies
- Uses `std::cmp::Ordering` and standard hash traits.
- Uses `url::form_urlencoded::byte_serialize` to encode git reference values when requested.

## Integration points
- `lockfile.rs` relies on ordering and hashing here for `TomlLockfileSourceId`.
- `package_id_spec.rs` uses `protocol`, `GitReference::from_query`, and `pretty_ref` when parsing and displaying source-backed package IDs.

## Risks
- The comments are explicit that changing ordering or hashing affects lockfile serialization and on-disk download-cache layout.
- Query parsing ignores unknown parameters, which is flexible but may silently discard future extensions unless coordinated elsewhere.
- Sparse registries intentionally return `None` from `protocol`, so callers that always expect a prefix can misformat them.

## Test/build signals
- No direct unit tests in this file.
- Stability expectations are documented inline, and downstream tests like lockfile parsing implicitly exercise the behavior.
