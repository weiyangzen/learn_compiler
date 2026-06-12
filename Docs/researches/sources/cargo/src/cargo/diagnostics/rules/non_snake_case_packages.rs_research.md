# Research: sources/cargo/src/cargo/diagnostics/rules/non_snake_case_packages.rs

## Purpose
This restriction lint reports package names that are not snake_case.

## Important APIs/Data Structures
- Static `LINT` metadata defines the rule.
- `lint_package` delegates to `lint_package_inner`.
- `lint_package_inner` compares the package name to `heck::ToSnakeCase`.

## Control Flow
The function exits early for already-snake-case names. Otherwise it emits a primary diagnostic, adds the source note, and prefers patching `package.name` directly. If no TOML span is available it falls back to a file-stem replacement suggestion based on the manifest path.

## Dependencies
It depends on `Package` manifest accessors, `heck`, diagnostics report helpers, and cargo-util-terminal report primitives.

## Integration Points
This is the package analogue of `non_snake_case_features` and structurally mirrors `non_kebab_case_packages`. The pair exposes alternative naming conventions as configurable lints rather than hard policy.

## Risks
The same fallback caveat applies as in the kebab-case package rule: directory names are only a heuristic stand-in when no manifest span is available. Otherwise the implementation is low-complexity.

## Test/Build Signals
No local tests are present. Downstream diagnostics tests should be sufficient because the code path is small and deterministic.
