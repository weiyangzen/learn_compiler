# Research: sources/cargo/tests/testsuite/lints/missing_lints_inheritance.rs

## Purpose
This file tests the `cargo::missing_lints_inheritance` warning. It ensures Cargo suggests an explicit `[lints]` section when a workspace defines lint policy but member manifests neither inherit it nor explicitly opt out.

## Important APIs/Data Structures
- `project()` builds a workspace root plus one member crate in several manifest variants.
- `p.cargo("fetch -Zcargo-lints")` is sufficient because the lint is manifest-oriented and does not require compilation.
- The meaningful manifest states are: no workspace lints, workspace lints with no member `[lints]`, empty member `[lints]`, and explicit `workspace = true`.

## Control Flow
- `no_lints` proves Cargo stays silent when the workspace has no lint policy to inherit.
- `ws_lints` is the core warning case; it asserts both inheritance and intentional-noninheritance help suggestions.
- `empty_pkg_lints` confirms that an empty `[lints]` table suppresses the warning by making the member's intent explicit.
- `inherit_lints` confirms explicit inheritance also suppresses the warning.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::project`, `cargo_test_support::str`.

## Integration Points
- Integrates workspace manifest scanning, package manifest scanning, and the lint suggestion system that synthesizes TOML edits.
- Closely tied to the broader workspace lint inheritance model used by `unknown_lints` and `lints/mod.rs`.

## Risks
- The distinction between "missing `[lints]`" and "empty `[lints]` means intentional noninheritance" is subtle. Refactors could accidentally collapse those cases.
- Help text includes concrete insertion locations; formatting or parser span changes can break the usefulness of the suggestion even if the warning still fires.

## Test/Build Signals
- The warning case matches exact stderr including both help alternatives.
- Silent cases are meaningful: empty stderr is the success signal for explicit opt-out and explicit inheritance.
