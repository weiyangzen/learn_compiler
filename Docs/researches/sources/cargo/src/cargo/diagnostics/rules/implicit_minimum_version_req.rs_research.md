# Research: sources/cargo/src/cargo/diagnostics/rules/implicit_minimum_version_req.rs

## Purpose
This pedantic lint finds dependency version requirements that omit explicit `major.minor.patch` lower bounds, such as `"1"` or `"1.0"`, and suggests a more explicit requirement string.

## Important APIs/Data Structures
- Static `LINT` metadata documents the rule and leaves it opt-in via the `PEDANTIC` group.
- `lint_package` scans package dependency entries, including target-specific tables.
- `lint_workspace` scans `[workspace.dependencies]`.
- Helper functions: `span_of_version_req`, `report`, `get_suggested_version_req`, and `target_key_for_platform`.

## Control Flow
Both package and workspace entry points iterate dependency requirements and call `get_suggested_version_req`. That helper only rewrites caret or `>=` comparators missing minor/patch components, filling missing pieces with zero and normalizing the textual form. For each dependency needing a rewrite, `report` locates the precise span of the version requirement, emits a primary annotation, and builds a patch replacing the shorthand with the explicit requirement. Package mode needs `target_key_for_platform` to map parsed `Platform` values back to the original TOML target keys for span lookup.

## Dependencies
It depends on `semver`, `cargo_platform::Platform`, Cargo `Manifest`/`Package`/`Workspace` types, `OptVersionReq`, TOML span helpers, and cargo-util-terminal reporting primitives.

## Integration Points
The rule is registered twice in `PARSE_PASS_RULES`: once for workspace dependencies and once for package dependencies. It integrates with normalized dependency metadata produced by Cargo's manifest layer and with lint-level policy from `lint.rs`.

## Risks
The rule deliberately performs a lossy suggestion: spacing is normalized and caret syntax may be stripped in the replacement. That is acceptable for diagnostics but means it is not a semantic-preserving pretty-printer. Target-specific dependency path reconstruction is another fragile area; if TOML/Platform mapping changes, diagnostics may lose spans for `target.'cfg(...)'.dependencies`.

## Test/Build Signals
There are no local tests, which leaves its semver rewrite logic dependent on broader diagnostics coverage. Because the implementation has several helper functions and conditional cases, dedicated integration tests are important for package, workspace, and target-specific dependency tables.
