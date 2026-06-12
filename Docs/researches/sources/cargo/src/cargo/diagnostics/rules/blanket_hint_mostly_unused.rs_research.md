# Research: sources/cargo/src/cargo/diagnostics/rules/blanket_hint_mostly_unused.rs

## Purpose
This workspace lint flags blanket use of `hint-mostly-unused`, especially on `profile.*.package."*"` or similar broad scopes, because the optimization hint is only beneficial for selectively chosen dependencies.

## Important APIs/Data Structures
- Static `LINT` metadata classifies the rule as `SUSPICIOUS`.
- `lint_workspace` scans workspace/package profile configuration for `hint_mostly_unused = true`.
- It records candidate TOML key paths plus a boolean indicating whether the diagnostic should offer a per-package scoping patch.

## Control Flow
The rule walks the manifest's profile tables through `MaybePackage::profiles()`, collecting matches from top-level profile entries, `build-override`, and `package."*"`. For each hit it builds a primary report, tries to anchor spans with `get_key_value_span`, and either emits a help patch inserting `.package.<pkg_name>` or a plain help note telling the user to scope the hint more narrowly. Only the first emitted report includes the lint-source note.

## Dependencies
It depends on profile schema types like `ProfilePackageSpec`, on `MaybePackage` workspace accessors, and on the diagnostics report helpers plus cargo-util-terminal snippet/patch types.

## Integration Points
`rules/mod.rs` registers it as a workspace lint. It integrates with the same workspace manifest/profile data accessed by build configuration code, but uses that data purely for reporting questionable optimization settings.

## Risks
The rule encodes a strong opinion that global use is always wrong. If Cargo's optimizer semantics change, or if additional profile shapes gain `hint-mostly-unused`, this rule could become incomplete or noisy. Patch generation is also path-sensitive and depends on accurate TOML span lookup.

## Test/Build Signals
No local tests are present. The best signals would come from diagnostics tests covering profile tables, wildcard package scopes, and build-override cases.
