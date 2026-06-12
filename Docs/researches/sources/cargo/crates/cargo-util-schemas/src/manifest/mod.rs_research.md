# Research: sources/cargo/crates/cargo-util-schemas/src/manifest/mod.rs
## Purpose
- Implements Cargo's low-level `Cargo.toml` schema model, including package metadata, workspace inheritance, dependencies, targets, profiles, lints, and helper wrapper types.

## Important APIs/data structures
- `TomlManifest` is the top-level manifest object and carries aliases like `package` or `project`, dashed and underscored dependency tables, and `_unused_keys` bookkeeping.
- `TomlPackage`, `TomlWorkspace`, `InheritablePackage`, and `TomlPlatform` represent the main nested manifest sections.
- `InheritableField<T>` and specialized aliases like `InheritableString`, `InheritableSemverVersion`, and `InheritableRustVersion` encode either literal values or `{ workspace = true }`.
- `InheritableDependency`, `TomlDependency`, and `TomlDetailedDependency` model simple and detailed dependency syntax, including path, git, registry, artifact, visibility, and default-feature settings.
- `TomlProfiles`, `TomlProfile`, `TomlTarget`, `InheritableLints`, `TomlLint`, `Hints`, `StringOrVec`, `StringOrBool`, `TomlPackageBuild`, and related newtypes cover the rest of the manifest grammar.

## Control flow
- Most parsing is serde-driven, but custom `Deserialize` impls distinguish unions that TOML alone cannot disambiguate cleanly, such as inheritable values, booleans versus dependency tables, and string-or-sequence wrappers.
- `TomlManifest` exposes normalization/accessor helpers that collapse aliases like `project` versus `package`, `dev-dependencies` versus `dev_dependencies`, and inherited lints.
- `TomlPackage` normalization helpers return `UnresolvedError` whenever a field is inherited instead of locally concrete, making unresolved workspace state explicit.
- `TomlDependency` parsing accepts a plain version string or a detailed table; boolean inputs intentionally fail with a special diagnostic that points users toward `.workspace = true`.
- `TomlProfile::merge` performs a field-wise overlay, recursively merging package-specific and build-override profile blocks.

## Dependencies
- Uses `serde`, `serde_untagged`, `serde_value`, `toml::Value`, `semver`, `PathBuf`, and ordered maps/sets.
- Reuses `crate::core::PackageIdSpec`, `manifest::RustVersion`, and internal `restricted_names` validation wrappers.
- Optional schema generation depends on `schemars` and `crate::schema::TomlValueWrapper`.

## Integration points
- Central schema backbone for Cargo manifest parsing and for tools that need raw manifest structure without full semantic resolution.
- Feeds schema generation into `manifest.schema.json`.
- Integrates with `restricted_names` via typed validated names and with workspace inheritance logic through unresolved-vs-concrete accessor methods.
- Connects to source/package reference parsing through dependency fields and profile package specs.

## Risks
- The file is large and encodes many compatibility aliases, so accidental behavior changes can break old manifests even when types still compile.
- Several custom deserializers use `serde_value` cloning to probe alternate shapes; that is robust but subtle and easy to regress.
- `UnresolvedError` is the mechanism for inherited workspace values, so callers that assume normalization always succeeds will mis-handle workspace manifests.
- Ordering comments on package/profile serialization matter because TOML tables cannot appear before later scalar keys.

## Test/build signals
- Contains an `unstable-schema` snapshot test that dumps and compares the manifest schema.
- Build-time coverage is broad because many other modules import these types directly.
- The strongest local signals are custom serde impls, merge behavior, and alias-preserving accessors; many semantics rely on downstream Cargo tests outside this subset.
