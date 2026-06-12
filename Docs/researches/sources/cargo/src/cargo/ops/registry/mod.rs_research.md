# Research: sources/cargo/src/cargo/ops/registry/mod.rs

## Purpose
This file is the shared infrastructure for registry-facing Cargo operations. It defines registry-selection types, credential configuration representation, registry client creation, source replacement handling, and publish-registry inference.

## Important APIs/Data Structures
- `RegistryOrIndex`: discriminates `--registry` and `--index`.
- `RegistryCredentialConfig`: describes token, credential-process, asymmetric-key, or no-credential configuration.
- `registry(...)`: central helper that builds a `crates_io::Registry` client plus `RegistrySource`.
- `get_source_id` and `get_source_id_with_package_id`: map CLI selection and package context to source IDs.
- `RegistrySourceIds { original, replacement }`: splits auth/lockfile identity from transport source identity.
- `infer_registry(pkgs)`: derives a publish target from package metadata.
- `RegistryClient`: small adapter implementing `crates_io::HttpClient` on top of Cargo’s async HTTP client.

## Control Flow
- `registry` validates index/token combinations, caches command-line tokens if present, loads the remote registry source, optionally invalidates caches, fetches registry config, checks API support, and acquires a read or write token when required.
- Source-ID helpers first determine the nominal source from CLI/defaults, then resolve built-in and user-configured replacements.
- The default no-flag path rejects user-defined source replacement unless the user explicitly disambiguates with `--registry`, which prevents accidental API operations against a replaced source.
- `get_source_id_with_package_id` adds package-aware logic so local package sources can be reused when appropriate.
- `infer_registry` scans selected packages’ `package.publish` settings and either picks a unique registry, returns `None`, or errors on ambiguity/conflict.

## Dependencies
- Depends on `crates_io`, `cargo_credential`, `SourceConfigMap`, `RegistrySource`, and Cargo auth/network/cache-lock infrastructure.
- Uses `SourceId` and `PackageId` from Cargo core.

## Integration Points
- All registry commands in sibling modules rely on these helpers.
- The original/replacement source split is central: auth and lockfiles use `original`, while querying/publishing uses `replacement`.
- Publish flows consume `infer_registry` to avoid requiring `--registry` when package metadata is unambiguous.

## Risks
- Source replacement semantics are subtle and security-sensitive; mistakes here would misroute API traffic or credentials.
- The dual-source-ID model is correct but non-obvious, so later maintainers can easily mix `original` and `replacement`.
- `infer_registry` intentionally errors in ambiguous workspace cases, which is correct but easy for users to perceive as inconsistent.

## Test/Build Signals
- Strong runtime signals include replacement-related error messages, index-without-token rejection, and API-support failures.
- This file is a good candidate for matrix tests over crates.io, alternate registries, explicit indexes, and source-replacement configurations.
