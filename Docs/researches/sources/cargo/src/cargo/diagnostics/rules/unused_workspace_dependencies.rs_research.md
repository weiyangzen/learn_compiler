# Research: sources/cargo/src/cargo/diagnostics/rules/unused_workspace_dependencies.rs

## Purpose
This workspace lint finds entries in `[workspace.dependencies]` that no member manifest actually inherits with `workspace = true`.

## Important APIs/Data Structures
- Static `LINT` metadata places the rule in `SUSPICIOUS`.
- `lint_workspace` collects declared workspace dependency names and the set of inherited names across all members.
- `is_inherited` identifies `InheritableDependency::Inherit(_)`.
- `IndexSet` preserves deterministic ordering while doing set subtraction.

## Control Flow
The rule reads original workspace dependency keys, then iterates every member manifest and accumulates inherited dependency names across normal, build, dev, and target-specific dependency tables. It computes `workspace_deps - inherited_deps` and emits a report for each unused entry. When possible it highlights the exact TOML key and suggests deleting the unused dependency entry.

## Dependencies
It depends on `InheritableDependency`, `Workspace`/`MaybePackage`, `IndexSet`, diagnostics span/path helpers, and cargo-util-terminal reporting primitives.

## Integration Points
This is a workspace-scoped rule in `PARSE_PASS_RULES`. It relies on original TOML rather than normalized data because inheritance intent is an author-written property, not just effective dependency resolution state.

## Risks
The rule only tracks explicit inheritance, which matches its stated purpose but means non-inherited yet semantically mirrored dependencies are still flagged. It also assumes member manifests are loadable and have original TOML; missing original TOML aborts early and suppresses further diagnostics.

## Test/Build Signals
No local tests are present. Valuable integration scenarios include inherited dependencies in all supported dependency tables, target-specific inheritance, and unused declarations at the workspace root.
