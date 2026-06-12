# Research: sources/cargo/src/cargo/diagnostics/rules/redundant_readme.rs

## Purpose
This style lint flags explicit `package.readme` entries that Cargo could infer automatically from the standard default README filenames.

## Important APIs/Data Structures
- Static `LINT` metadata defines the rule.
- `lint_package` delegates to `lint_package_inner`.
- `lint_package_inner` inspects `original_toml` rather than only normalized TOML so it can tell whether the author explicitly wrote `readme`.
- `DEFAULT_README_FILES` from `util::toml` defines the inferable filenames.

## Control Flow
The rule exits unless the original manifest explicitly contains a string-valued `package.readme` and that string is one of Cargo's default readme names. When it matches, it emits a primary annotation covering the field, adds the source note, and suggests deleting the field. As with `redundant_homepage`, it extends the deletion span when the field is present in workspace-inherited form.

## Dependencies
It depends on `InheritableField`, `StringOrBool`, Cargo manifest/original TOML accessors, `DEFAULT_README_FILES`, and diagnostics span/report helpers.

## Integration Points
The key integration detail is its use of `original_toml`: normalized TOML may already reflect inferred values, which would make it impossible to distinguish explicit boilerplate from inferred defaults.

## Risks
The rule is intentionally conservative and only recognizes the built-in default filenames. If Cargo's inference rules expand, this list must stay in sync. Using original rather than normalized TOML is necessary but also means missing original data suppresses the lint entirely.

## Test/Build Signals
There are no local tests. Integration coverage should verify explicit default names, non-default names, and inherited/readme-disabled forms.
