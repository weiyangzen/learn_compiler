# Research: sources/cargo/src/cargo/diagnostics/rules/non_kebab_case_packages.rs

## Purpose
This restriction lint reports package names that are not kebab-case.

## Important APIs/Data Structures
- Static `LINT` metadata defines the rule.
- `lint_package` delegates to `lint_package_inner`.
- `lint_package_inner` compares `manifest.name()` with `heck::ToKebabCase`.

## Control Flow
If the package name already matches kebab case, the rule exits. Otherwise it emits a primary diagnostic on `package.name` when the TOML span is available, adds the source note, and prefers a direct patch to `package.name`. If a span cannot be found, it falls back to a file-stem-based suggestion derived from the manifest path.

## Dependencies
It depends on `Package` manifest metadata, `heck`, diagnostics report helpers, and cargo-util-terminal report types.

## Integration Points
As a package lint it plugs directly into `passes.rs`. It also mirrors the structure of the snake-case package rule, so the pair forms a deliberate naming-policy family.

## Risks
The fallback file-stem suggestion is less precise than the normal TOML patch path and may be surprising because package naming and directory naming are only loosely related. Otherwise the logic is simple.

## Test/Build Signals
There are no local tests. Integration tests should be enough because the algorithm is straightforward and mostly depends on span availability.
