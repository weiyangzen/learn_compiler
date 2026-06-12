# Research: sources/cargo/src/cargo/ops/cargo_add/crate_spec.rs

## Purpose
`crate_spec.rs` parses the user-facing crate specifier syntax accepted by `cargo add`, turning strings like `serde` or `serde@1.0` into a validated package name plus optional version requirement.

## Important APIs/Data Structures
- `CrateSpec` stores `name: String` and `version_req: Option<String>`.
- `CrateSpec::resolve` parses and validates the input string.
- `to_dependency` converts the parsed spec into a mutable TOML dependency entry.
- Accessors `name()` and `version_req()` expose the parsed fields.

## Control Flow
`resolve` splits on the first `@`, validates the package name with `PackageName::new`, and includes a helpful recovery path for common mistakes where a version was appended without `@`. It scans characters until it finds one invalid for a package name, inserts `@` at that point, and if that hypothetical input parses it returns an error suggesting the corrected form. If a version segment exists, it is validated as a `semver::VersionReq`, with a special-case help message when the user wrote a `v` prefix. `to_dependency` then creates a `Dependency` and, when a version requirement exists, attaches a `RegistrySource`.

## Dependencies
It depends on `anyhow::Context`, `PackageName` from `cargo_util_schemas`, `semver`, `unicode_ident`, `Dependency`, and `util::toml_mut::dependency::RegistrySource`.

## Integration Points
This file sits on the input-validation path for `cargo add`. Its output feeds manifest mutation code through `Dependency`, so it bridges CLI syntax into Cargo's dependency-editing model.

## Risks
The parser deliberately uses the first `@` as a separator, so unusual names or future syntax extensions would need care. The recovery heuristic for missing `@` is user-friendly but branchy, and small changes can affect which malformed inputs get a specific suggestion versus a generic package-name error.

## Test/Build Signals
No local tests are shown in this file. Because the behavior is user-facing and error-message-sensitive, command-level tests for valid specs and malformed inputs are the main likely safety net.
