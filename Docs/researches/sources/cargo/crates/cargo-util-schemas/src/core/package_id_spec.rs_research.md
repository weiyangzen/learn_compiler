# Research: sources/cargo/crates/cargo-util-schemas/src/core/package_id_spec.rs
## Purpose
- Parses and formats Cargo package identifier specifications that may include name, partial version, source URL, and source kind.

## Important APIs/data structures
- `PackageIdSpec` stores `name: String`, `version: Option<PartialVersion>`, `url: Option<Url>`, and `kind: Option<SourceKind>`.
- Builder-style methods `with_version`, `with_url`, and `with_kind` support incremental construction.
- `parse`, `from_url`, `parse_spec`, and `strip_url_protocol` implement the core parsing logic.
- Errors combine URL/protocol parsing failures, `PartialVersionError`, and package-name validation failures from `PackageName::new`.

## Control flow
- `parse` first classifies the input as URL-like, path-like, or plain package spec.
- URL inputs go through `from_url`, which peels protocol prefixes like `git+`, `registry+`, `sparse+`, or `path+file`, validates query usage, extracts fragments, and derives `SourceKind`.
- Non-URL specs are split on the last `@` or `:` by `parse_spec`, then version text is parsed as `PartialVersion`.
- `Display` reconstructs a normalized textual form, re-adding protocol prefixes, git query strings, name fragments, and version suffixes as needed.

## Dependencies
- Uses `url::Url` for parsing and normalization.
- Uses `semver::Version` and `PartialVersion` for version matching and conversion.
- Uses `SourceKind` and `GitReference` to model source identity.
- Uses manifest-layer `PackageName` plus restricted-name validation to reject invalid package names.

## Integration points
- Feeds Cargo CLI and message surfaces that need a stable serialized package identifier.
- Bridges manifest semantics with source parsing by validating names against manifest rules while accepting URL-backed IDs.
- `messages::PackageList` serializes this type directly.

## Risks
- Path-like inputs that exist on disk are intentionally rejected with a "maybe file URL" diagnostic, which improves UX but means behavior depends on the current working directory.
- `strip_url_protocol` reparses via string splitting; malformed or future multi-`+` protocol shapes could be fragile.
- Sparse registry handling intentionally keeps the `sparse+` prefix in the URL while other kinds strip it, so consumers must respect that asymmetry.

## Test/build signals
- The doc comment on `parse` includes runnable examples covering plain names, versions, git URLs, registry URLs, and file URLs.
- There are no local unit tests in this file, so correctness mainly relies on type-level compilation and downstream usage/tests.
