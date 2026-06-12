# Research: sources/cargo/src/cargo/util/context/schema.rs

## Purpose
This file defines typed schema structs and enums for major Cargo config tables. It is the declarative layer that `GlobalContext::get` deserializes into after raw config loading.

## Important APIs/data structures
- Table schemas: `CargoHttpConfig`, `CargoFutureIncompatConfig`, `CargoNetConfig`, `CargoSshConfig`, `CargoBuildConfig`, `CargoResolverConfig`, `TermConfig`.
- Supporting enums/types:
  - `CargoFutureIncompatFrequencyConfig`
  - `SslVersionConfig` and `SslVersionConfigRange`
  - `JobsConfig`
  - `WarningHandling`
  - `IncompatibleRustVersions`
  - `FeatureUnification`
  - `ProgressConfig` and `ProgressWhen`
  - `EnvConfigValue` and `EnvConfig`.
- Special wrappers:
  - `BuildTargetConfig` with `values(cwd)`
  - `CargoBuildAnalysis`.

## Control flow
Most types deserialize directly with `serde(rename_all = "kebab-case")`. A few use custom logic: `SslVersionConfig`, `JobsConfig`, and `BuildTargetConfigInner` accept multiple input shapes through untagged deserialization; `ProgressConfig` validates that `when = "always"` requires `width`; `EnvConfigValue` distinguishes plain strings from `{ value, force, relative }` objects and resolves relative entries at use time.

## Dependencies
It depends on `serde`, `serde_untagged`, `ConfigRelativePath`, `StringList`, `Value`, standard collections/path types, and `CargoResult`.

## Integration points
`GlobalContext` caches and returns these schemas for `[http]`, `[net]`, `[build]`, `[resolver]`, `[term]`, and `[env]`. Build orchestration, networking, terminal behavior, and environment injection all depend on these strongly typed forms.

## Risks
- Multi-shape config fields increase backward compatibility but also widen parsing surface.
- Validation is localized; any schema that needs semantic checks beyond shape must remember to implement them here or in callers.
- `BuildTargetConfig::values` rewrites `.json` entries relative to definition root, so wrong `Definition` handling elsewhere changes target resolution.

## Test/build signals
No direct tests are defined here. The heavy use of serde derives and a few focused custom deserializers suggests this module is meant to stay data-centric and low in side effects.
