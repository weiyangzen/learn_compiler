# Research: sources/cargo/src/cargo/diagnostics/rules/mod.rs

## Purpose
`rules/mod.rs` is the static registry for Cargo manifest diagnostics. It wires concrete rule modules into parse-pass execution, publishes the master lint and lint-group lists, and contains consistency tests that keep the registry synchronized.

## Important APIs/Data Structures
- `PARSE_PASS_RULES` is the ordered execution table consumed by `passes.rs`.
- `LINTS` is the canonical slice of all lint descriptors exposed by the diagnostics subsystem.
- `LINT_GROUPS` holds built-in lint groups like `CORRECTNESS`, `STYLE`, `SUSPICIOUS`, and hidden unstable test-only groups.
- `find_lint_or_group` resolves a configured lint/group name to its default level and optional feature gate.
- File-local constants such as `CARGO_LINTS_MSRV` and the group definitions encode global policy defaults.

## Control Flow
This module has almost no runtime branching beyond `find_lint_or_group`; its main job is declaring the static order of rules. The order intentionally groups diagnostics by scope and by default severity. At runtime, `passes.rs` iterates `PARSE_PASS_RULES`, and rules themselves consult `LINTS`/`LINT_GROUPS` for docs, unknown-lint detection, and level resolution.

## Dependencies
It depends on all sibling rule modules, `ParsePassRule` from `passes.rs`, `LintGroup`/`LintLevel`, and `Feature` for gated groups. The test module also depends on `itertools`, `snapbox`, and filesystem reads to inspect sibling source files.

## Integration Points
Adding a new lint requires touching this file in three places: declare the module, add the lint to `PARSE_PASS_RULES` at the correct scope/order, and add its descriptor to `LINTS`. Unknown-lint diagnostics and user-facing lint documentation both depend on this registry being authoritative.

## Risks
The registry is easy to desynchronize. A rule can exist on disk but never run if omitted from `PARSE_PASS_RULES`, or be runnable but undocumented if omitted from `LINTS`. Ordering also matters because it affects output grouping and the structural tests' expectations.

## Test/Build Signals
This file has strong structural tests. They verify no lint group defaults to `forbid`, ensure `LINTS`, `LINT_GROUPS`, and `PARSE_PASS_RULES` remain sorted as intended, and confirm that every rule module exposing `LINT` is represented in the registry. These tests are the primary maintenance guard for the diagnostics catalog.
