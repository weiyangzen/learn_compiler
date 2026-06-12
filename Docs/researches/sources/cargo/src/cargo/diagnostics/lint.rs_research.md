# Research: sources/cargo/src/cargo/diagnostics/lint.rs

## Purpose
`lint.rs` defines Cargo's lint metadata model and the algorithm for turning manifest `[lints.cargo]` configuration plus default group policy into an effective `LintLevel`.

## Important APIs/Data Structures
- `Lint` describes one lint: `name`, `desc`, `primary_group`, optional `msrv`, optional unstable `feature_gate`, and optional docs text.
- `LintLevelProduct` bundles the chosen `LintLevel` with its `LintLevelSource`.
- `LintLevel` is the severity enum `Allow | Warn | Deny | Forbid` with helpers like `to_diagnostic_level`, `is_warn`, `is_error`, and `force`.
- `LintLevelSource` distinguishes default behavior from explicit manifest configuration.
- `LintGroup` captures default severity, description, and optional feature gate for a group name.
- `level_priority` reads a named lint/group override from `TomlToolLints` and returns `(level, source, priority)`.

## Control Flow
`Lint::level` is the core algorithm. It first short-circuits to `Allow` when an unstable feature gate is not enabled or when the package/workspace rust-version is below the lint's supported MSRV. It then computes priority tuples for the lint name and for its primary group, and chooses the stronger one with `max_by_key`. The ordering prefers `forbid`, then user-specified settings over defaults, then higher explicit priority, with reverse-name ordering as a deterministic tie-breaker.

## Dependencies
The file depends on `cargo_util_schemas::manifest` for schema enums and rust-version handling, `cargo_util_terminal::report::Level` for diagnostic mapping, and Cargo `Features`/`Feature` types for unstable lint gating.

## Integration Points
Every rule in `diagnostics/rules` is described by one `Lint`. `passes.rs` uses `Lint::level` and `level_priority` while deciding whether a rule should run. Documentation generation also depends on the optional markdown docs embedded here.

## Risks
This file controls lint enablement policy globally. Mistakes in MSRV compatibility, feature-gate handling, or the precedence ordering between lint-specific and group-level settings would silently change which diagnostics run. Because the tie-breaking is somewhat non-obvious, future maintainers can easily introduce ordering regressions when adding new sources or priority semantics.

## Test/Build Signals
This file includes unit tests that check two core precedence cases: lint-specific overrides beat defaults, and group-level overrides can raise a lint's level. Those tests give direct coverage for the highest-risk decision logic.
