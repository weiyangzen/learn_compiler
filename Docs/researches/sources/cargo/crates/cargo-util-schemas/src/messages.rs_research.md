# Research: sources/cargo/crates/cargo-util-schemas/src/messages.rs
## Purpose
- Defines JSON-serializable message types for Cargo outputs, specifically the file listing emitted by `cargo package --list`.

## Important APIs/data structures
- `PackageList` contains the package ID spec plus a map from archive-relative paths to `PackageFile`.
- `PackageFile` is a tagged enum with `Copy { path }` and `Generate { path }` variants.

## Control flow
- There is no custom runtime logic; serde derives and enum tagging define the on-the-wire shape.
- `rename_all = "snake_case"` and `tag = "kind"` guarantee a stable JSON layout for consumers.

## Dependencies
- Uses `BTreeMap` and `PathBuf`.
- Depends on `crate::core::PackageIdSpec` for the package identifier payload.

## Integration points
- Used by Cargo commands that need to communicate package archive contents in machine-readable JSON.
- Consuming tools must understand the distinction between copied files and generated files, especially when `Generate` may or may not expose a backing path.

## Risks
- The API surface is small but externally consumed; tag or field-shape changes are breaking.
- Path serialization depends on `PathBuf` being JSON-safe in the current environment; upstream comments elsewhere note path serialization can fail in some contexts.

## Test/build signals
- No local tests in this file.
- Build signal is straightforward serde compilation and compatibility with `PackageIdSpec`.
