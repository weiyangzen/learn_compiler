# Research: sources/cargo/src/cargo/diagnostics/rules/unknown_lints.rs

## Purpose
This lint reports unknown names inside `[lints.cargo]` and tries to soften common mistakes by suggesting similar known lint or lint-group names.

## Important APIs/Data Structures
- Static `LINT` metadata puts the rule in the `SUSPICIOUS` group.
- `lint_manifest` gathers package and workspace cargo-lints tables.
- `lint_manifest_inner` identifies unknown names and renders per-entry diagnostics.
- It uses `LINTS`, `LINT_GROUPS`, and `find_lint_or_group` from `rules/mod.rs`.

## Control Flow
The rule extracts `workspace.lints.cargo` and `lints.cargo`, again skipping the workspace path for real packages. It scans configured keys and collects any that do not resolve through `find_lint_or_group`. For each unknown name, it builds a primary report on the offending TOML key, emits the shared "source" note only once, and optionally suggests a similar known lint/group by converting dashes to underscores and checking the registries.

## Dependencies
It depends on schema type `TomlToolLints`, `ManifestFor`, span/path helpers, and the static lint registry.

## Integration Points
This is a manifest-scoped lint rule in `PARSE_PASS_RULES`. It protects the user-facing lint configuration interface and depends on the registry staying authoritative.

## Risks
Because it reads the registry directly, any missing or stale registry entry will create false "unknown" diagnostics. The similarity heuristic is intentionally narrow; changing naming conventions across the registry could degrade help quality without changing the primary error behavior.

## Test/Build Signals
There are no local tests here. Structural tests in `rules/mod.rs` indirectly support this rule by ensuring the registry is complete and current, which is essential for avoiding false positives.
