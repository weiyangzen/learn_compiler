# Research: sources/cargo/src/cargo/diagnostics/rules/non_snake_case_features.rs

## Purpose
This restriction lint is the snake-case counterpart to `non_kebab_case_features`, warning when feature names are not snake_case.

## Important APIs/Data Structures
- Static `LINT` metadata places it in the `RESTRICTION` group.
- `lint_package` delegates to `lint_package_inner`.
- `lint_package_inner` iterates effective feature names and rewrites them with `heck::ToSnakeCase`.

## Control Flow
The logic mirrors the kebab-case version: it flags feature names whose snake-case form differs, tries to span either an explicit `[features]` entry or an optional dependency that generated the feature, emits the source note, and offers a patch only when an actual `features` key exists in the manifest.

## Dependencies
It depends on `Package` summary/manifest state, `heck`, diagnostics span helpers, and cargo-util-terminal reporting types.

## Integration Points
The file shares the same integration pattern as the kebab-case feature rule but enforces a competing naming style. Because both are registered lints, Cargo lets users opt into whichever convention they want.

## Risks
Running both snake-case and kebab-case feature lints together would intentionally create tension for some names; that is a policy consequence of exposing both conventions, not a code bug. Like its sibling, it is also sensitive to how implicit optional-dependency features are surfaced.

## Test/Build Signals
No local tests appear in the file. Expected validation comes from diagnostics tests comparing annotations for explicit and implicit feature names.
