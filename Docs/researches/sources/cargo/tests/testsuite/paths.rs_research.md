# Research: sources/cargo/tests/testsuite/paths.rs

## Purpose
This file targets the older `paths` override feature in `.cargo/config.toml`. Its focus is narrower than `path.rs`: it checks that path overrides can replace crate sources, warns when the override mutates the dependency graph, and rejects unsupported environment-driven override configuration.

## Important APIs/Data Structures
- `cargo_test_support::registry::Package` seeds registry crates so overrides can replace them.
- `project()` constructs a root package plus one or more local override crates such as `a1`/`a2` or `bar`/`bar2`.
- `.cargo/config.toml` `paths = ["..."]` is the primary configuration surface under test.
- `str!` snapshots assert exact warnings and help text.

## Control Flow
`broken_path_override_warns` proves that replacing a crate with another crate of the same name/version but a different dependency list is still permitted, but emits a warning because it can cause buggy recompiles and graph changes. `override_to_path_dep` validates that an override crate may itself depend on another path dependency. `paths_ok_with_optional` shows that equivalent optional dependency declarations are acceptable, while `paths_add_optional_bad` shows that adding or altering optional dependencies changes the graph and triggers the same warning path. `env_paths_overrides_not_supported` closes the file by asserting that path overrides are intentionally ignored when expressed through environment-variable config translation.

## Dependencies
- `crate::prelude::*` for the harness.
- `cargo_test_support::{basic_manifest, project}` for synthetic manifests and workspaces.
- Registry support for the crates that the override replaces or references transitively.

## Integration Points
- Config parsing of `paths` overrides.
- Resolver comparison between original and overridden dependency graphs.
- Diagnostic/help text that steers users from `paths` to `[patch]` for graph-changing overrides.
- Optional dependency handling inside override candidates.

## Risks
- `paths` is legacy behavior with known limitations; changes may unintentionally broaden or narrow what graph differences Cargo tolerates.
- Warning text is part policy and part UX, so it can churn when Cargo revisits the feature.
- Optional-dependency equivalence is subtle; incorrect normalization could generate false warnings or miss real graph mutations.
- Environment-variable config behavior is easy to accidentally enable while expanding generic config support.

## Test/Build Signals
- Success tests end in normal `check` output with the override crate path in the build line.
- Graph-change scenarios assert a multi-paragraph warning explaining that the behavior is currently allowed but buggy.
- The unsupported env-config case acts as a guardrail that no registry replacement occurs when only env-derived config is present.
