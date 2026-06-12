# Research: sources/cargo/tests/testsuite/lints_table.rs

## Purpose
This file is the broad testsuite for Cargo manifest `[lints]` handling. It covers table parsing, invalid shapes and names, workspace inheritance rules, precedence relative to attributes and rustflags, rustdoc/doctest behavior, warning policy for unsupported `lints.cargo`, and execution of a dummy Cargo manifest lint under `-Zcargo-lints`.

## Important APIs and Data Structures
The main fixtures are `project()` and `Package::new(...).publish()`, with `str!` snapshots driving exact stderr matching. The important manifest structures are `[lints.rust]`, `[lints.rustdoc]`, `[workspace.lints.*]`, `[lints] workspace = true`, and map-form lint values like `{ level = "deny", priority = -1 }`. The tests also use environment variables such as `RUSTFLAGS` and nightly masquerading for `cargo-lints` and `profile-rustflags`.

## Control Flow
The file starts with parser and schema validation: malformed top-level `lints`, unknown tools, invalid value types, tool injection, and redundant tool prefixes. It then moves into semantic behavior: package-local lint denial, workspace inheritance, conflicts between package and workspace lint tables, attribute/rustflag/profile/config precedence, and priority ordering. The tail end checks rustdoc/doctest propagation and the feature-gating path for `lints.cargo`, including the cases where Cargo only warns that the key is unused versus actually executing the custom lint under nightly plus `-Zcargo-lints`.

## Dependencies
This file depends on the testsuite prelude, test support project/registry helpers, and stable/nightly differences in Cargo behavior. It also relies on rustc and rustdoc diagnostics being stable enough to pattern-match key lines like unsafe-code or broken-doc-link errors.

## Integration Points
The suite sits at multiple boundaries: manifest deserialization, lint-name normalization, workspace inheritance, command-line/config rustflag ordering, rustdoc/doctest invocation, and Cargo-specific lint execution. It is effectively the contract test for how manifest-defined lint policy is translated into rustc/rustdoc invocations and Cargo manifest diagnostics.

## Risks
This file is highly sensitive to message wording and to policy changes around precedence. A change in rustc flag ordering, lint-name validation, or the rule that package `lints` cannot override inherited `workspace.lints` will break snapshots quickly. The unsupported-`lints.cargo` warnings also encode current product messaging around nightly adoption.

## Test/Build Signals
Signals include parser failures with exact source spans, build failures caused by promoted rust/rustdoc lints, clean builds when overrides suppress those lints, and warning text that explains unsupported or enabled Cargo lint behavior. The file provides both positive execution evidence and negative "ignored/unused key" evidence for the same feature surface.
