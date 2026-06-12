# Research: sources/cargo/tests/testsuite/lints/unknown_lints.rs

## Purpose
This file tests the `cargo::unknown_lints` warning and how it interacts with workspace lint inheritance.

## Important APIs/Data Structures
- `project()` creates either a single-package manifest or a workspace root plus member.
- The unknown lint key is the placeholder `this-lint-does-not-exist`.
- Member manifests vary between explicit `[lints] workspace = true` and no `[lints]` section.

## Control Flow
- `default` checks the simplest case: an unknown key in `[lints.cargo]` warns by default on a package manifest.
- `inherited` places the unknown key in `[workspace.lints.cargo]` and confirms the warning points at the workspace manifest when a member explicitly inherits workspace lints.
- `not_inherited` keeps the unknown workspace lint but removes member inheritance, proving two diagnostics can coexist: the workspace-level unknown lint warning and the member-level `missing_lints_inheritance` warning.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::project`, `cargo_test_support::str`.

## Integration Points
- Integrates lint-table parsing with workspace inheritance rules and the separate `missing_lints_inheritance` lint.
- Shows that unknown workspace lints are still diagnosed on the workspace manifest even if some members do not inherit them.

## Risks
- Similar-name suggestion behavior is not exercised here, only the generic unknown-lint path; future contributors might confuse this file with the suggestion case in `lints/mod.rs`.
- The interaction with `missing_lints_inheritance` means warning ordering can matter for snapshot stability.

## Test/Build Signals
- All tests are warning-level and rely on exact stderr matching.
- The `not_inherited` case is the strongest signal because it validates composition of two independent manifest lints in one command.
