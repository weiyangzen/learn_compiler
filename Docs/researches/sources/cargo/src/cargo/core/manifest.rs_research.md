# Research: sources/cargo/src/cargo/core/manifest.rs

## Purpose
This file defines Cargo’s manifest-domain model after TOML parsing: real manifests, virtual workspace manifests, package metadata, targets, delayed warnings, and supporting serialization/display behavior. It acts as the bridge between parsed `Cargo.toml` content and the rest of Cargo’s package, target, and workspace logic.

## Important APIs/data structures
- `EitherManifest`: sum type over `Manifest` and `VirtualManifest`.
- `Manifest`: full package manifest model containing original/normalized TOML, `Summary`, target list, workspace/patch/replace data, feature and edition state, metadata, warnings, and package-level execution knobs.
- `VirtualManifest`: workspace-only manifest model without package/target state.
- `ManifestMetadata`: registry-uploaded package metadata plus environment-variable helpers.
- `Warnings` / `DelayedWarning`: delayed manifest diagnostics with criticality.
- `TargetKind`: target taxonomy for libs, bins, tests, benches, examples, and custom builds.
- `Target`: Arc-backed target description with constructors such as `lib_target`, `bin_target`, `custom_build_target`, `metabuild_target`, `example_target`, `test_target`, and `bench_target`.
- `TargetSourcePath`: encapsulates ordinary file-backed source paths vs metabuild-generated targets.
- `Manifest` APIs: `new`, `contents`, `document`, `original_toml`, `normalized_toml`, `summary`, `dependencies`, `targets`, `workspace_config`, `unstable_features`, `resolve_behavior`, `feature_gate`, `print_teapot`, `metabuild_path`, and many accessors.
- `VirtualManifest` mirrors the subset relevant for workspace roots.

## Control flow
Construction is mostly data assembly: `Manifest::new` and `VirtualManifest::new` accept already-parsed/normalized TOML plus derived package state and store it in stable domain objects. Callers then use accessors to feed resolution, compilation, publishing, and workspace logic. `Manifest::feature_gate` is the main policy checkpoint in this file: it requires the unstable `test_dummy_unstable` gate when `im-a-teapot` is present and the `per_package_target` gate when package target overrides are set. `print_teapot` is a testing/debug helper gated by a CLI unstable flag.

Target construction is declarative: each `*_target` constructor starts from a base `Target`, sets the `TargetKind`, path, name, feature requirements, host/test/doc flags, and special behavior such as disabling scrape examples for custom builds. Query methods (`is_lib`, `is_bin`, `is_example`, `is_compile_time_dependency`, `doctestable`, `rustc_crate_types`, and others) drive downstream build planning without exposing the internal representation.

Warnings are accumulated in-memory through `Warnings::add_warning` and `add_critical_warning`, allowing manifest parsing to defer emission until the caller decides whether the manifest is local or dependency-sourced.

## Dependencies
- Manifest schema types: `TomlManifest`, `TomlProfiles`, `Hints`, `RustVersion`.
- Compiler/resolver model: `CompileKind`, `CrateType`, `ResolveBehavior`, `RustdocScrapeExamples`.
- Core package types: `Dependency`, `PackageId`, `PackageIdSpec`, `Patch`, `SourceId`, `Summary`, `Edition`, `Feature`, `Features`, `WorkspaceConfig`.
- Utilities: `Filesystem`, `GlobalContext`, `short_hash`, `InternedString`.
- Serialization and URLs: `serde`, `toml`, `url::Url`, `semver::Version`.

## Integration points
- Package loading/parsing constructs `Manifest` or `VirtualManifest` from TOML schema objects.
- Resolver and package graph code consume `Summary`, dependency lists, patch/replace definitions, and resolver behavior.
- Compiler planning consumes `Target` and `TargetKind` queries to decide how each package is built.
- Publishing uses normalized TOML and `MANIFEST_PREAMBLE` for generated manifest output.
- Metadata env var generation feeds rustc build-script/compile-time environment behavior.
- `unused_deps.rs` reads manifest contents/document/spans and unstable feature state from this type for lint diagnostics.

## Risks
- The type aggregates many concerns, so subtle invariants are spread across constructors and downstream callers rather than locally enforced.
- `feature_gate` currently checks only a subset of unstable manifest behaviors; new manifest keys require coordinated additions here.
- `Target` is Arc-backed and mutable via `Arc::make_mut`, which is efficient but can make aliasing/mutation behavior less obvious.
- Delayed warnings rely on callers to actually emit them; missing emission paths can silently hide manifest issues.
- Normalized TOML is documented as partly publish-driven and partly runtime-driven, so callers must understand it is not a lossless mirror of the original file.

## Test/build signals
- No local `#[cfg(test)]` module appears in this file.
- The comment `It is used by cargo-c, please do not remove it` on `targets_mut` signals external API coupling beyond Cargo’s immediate internals.
- Multiple serialization/display impls and environment-variable helpers show this file serves both build-time execution and externally consumed metadata/output paths.
