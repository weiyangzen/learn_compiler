# Research: sources/cargo/src/cargo/core/dependency.rs

## Purpose
This file defines Cargo’s in-memory model for manifest dependencies, artifact dependencies, and patch metadata. It is the canonical representation used by manifest parsing, resolution, serialization, and compiler planning to describe what one package requests from another.

## Important APIs/data structures
- `Dependency { inner: Arc<Inner> }`: cheap-to-clone dependency handle with copy-on-write mutation.
- `Inner`: stores package name, `SourceId`, optional registry source, version requirement, `DepKind`, rename info, optional/public/default-feature flags, requested features, optional artifact metadata, and platform constraint.
- `SerializedDependency`: stable serialization view used for output/metadata.
- `DepKind`: `Normal`, `Development`, `Build`, with `kind_table()` for manifest table naming.
- Constructors/mutators: `parse`, `new_override`, `set_registry_id`, `set_public`, `set_kind`, `set_features`, `set_default_features`, `set_optional`, `set_source_id`, `set_version_req`, `set_platform`, `set_explicit_name_in_toml`, `set_artifact`.
- Query/matching APIs: `name_in_toml`, `package_name`, `source_id`, `version_req`, `toml_path`, `matches`, `matches_prerelease`, `matches_ignoring_source`, `matches_id`, `is_locked`, `is_transitive`, `is_build`, `is_optional`, `uses_default_features`, `features`, `artifact`, `maybe_lib`.
- Locking helpers: `lock_to(PackageId)` and `lock_version`.
- Artifact modeling: `Artifact`, `ArtifactTarget`, `ArtifactKind` plus parsers/validators.
- Patch modeling: `Patch` and `PatchLocation`.

## Control flow
`parse` validates a manifest version string into `VersionReq` and returns a mutable dependency shell produced by `new_override`. Most later manifest parsing logic mutates that shell through Arc-backed setters. Serialization goes through `serialized`, which conditionally exposes `public` only when the CLI unstable flag or cargo feature is enabled. Matching during resolution is centralized in `matches*` methods that compare package name, version requirement, and possibly source identity depending on `only_match_name`. Artifact dependencies are parsed by `Artifact::parse`, which converts string specifiers into `ArtifactKind` values, validates mutually exclusive/duplicate binary specs, and resolves target behavior through `ArtifactTarget`. Patch metadata wraps a `Dependency` and remembers where it was declared for diagnostics and provenance.

## Dependencies
- Version/platform primitives: `semver::VersionReq`, `cargo_platform::Platform`.
- Compiler targeting: `CompileKind`, `CompileTarget`.
- Core types: `CliUnstable`, `Feature`, `Features`, `PackageId`, `SourceId`, `Summary`.
- Utility types: `OptVersionReq`, `Definition`, `InternedString`.
- Serialization/tracing: `serde`, `tracing`.

## Integration points
- Manifest parsing builds and configures `Dependency` values from `Cargo.toml`.
- Resolver logic consumes `matches*`, `is_transitive`, source mapping, and version locking behavior.
- Publishing/metadata export uses `SerializedDependency`.
- Artifact dependency support feeds compile planning through `ArtifactTarget::to_compile_kind` and related resolution helpers.
- Unused dependency diagnostics rely on `Dependency::toml_path()` to recover the manifest location for a dependency entry.
- Patch and replace workflows use `Patch`, `PatchLocation`, and `lock_version`.

## Risks
- Many invariants are enforced with `assert!` rather than recoverable errors, especially around `public` and name emptiness.
- `only_match_name` creates a special matching mode that can broaden equality semantics if misused.
- Serialization of `public` depends on both CLI and feature state; callers must pass the correct policy context or outputs diverge.
- Artifact validation rejects duplicates and mixed `bin`/`bin:name` usage, so parser changes must preserve those guarantees.
- Arc-based mutability is efficient, but shared clones can obscure when a mutation causes a structural copy.

## Test/build signals
- No local `#[cfg(test)]` module appears in this file.
- The file implements `Serialize`, `Display`, and multiple parser paths, indicating it serves both build-time logic and external-facing metadata/reporting.
- `trace!` in `lock_to` suggests resolution/patch locking behavior is intended to be diagnosable during dependency solving.
