# Research: sources/cargo/src/cargo/diagnostics/rules/non_kebab_case_features.rs

## Purpose
This restriction lint warns when feature names are not kebab-case.

## Important APIs/Data Structures
- Static `LINT` metadata documents the rule as opt-in via the `RESTRICTION` group.
- `lint_package` delegates to `lint_package_inner`.
- `lint_package_inner` iterates `pkg.summary().features().keys()` and computes replacements with `heck::ToKebabCase`.

## Control Flow
For each feature name that changes under kebab-case conversion, the rule tries to anchor the problem to either the explicit `[features]` key or, for auto-generated features from optional dependencies, to the dependency declaration plus its `optional = true` field. It always emits the source note, and when an actual `[features]` key exists it also offers a patch replacing that key with the kebab-case form.

## Dependencies
It depends on `Package` summary/manifest data, `heck`, diagnostics span helpers, and cargo-util-terminal report/snippet/patch types.

## Integration Points
This is a package lint in `PARSE_PASS_RULES`. It bridges effective feature names from `Summary` back to raw manifest locations, which is why it consults both resolved package metadata and original TOML spans.

## Risks
Feature names can originate from optional dependencies, so not every reported name has a direct `[features]` table entry to patch. That makes diagnostics context-sensitive and vulnerable to schema changes in how implicit features are represented.

## Test/Build Signals
No local tests are present. Good behavioral coverage would include explicit features, optional-dependency-generated features, and no-op cases where names are already kebab-case.
