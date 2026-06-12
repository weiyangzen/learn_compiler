# Research: sources/cargo/src/bin/cargo/commands/fix.rs

## Purpose
This file implements `cargo fix`, including edition-migration modes, VCS cleanliness checks, and default target-expansion behavior before invoking Cargo’s rustfix pipeline.

## Important APIs/data structures
Key APIs are `cli()` and `exec`. Important structures are `Workspace`, `ops::FixOptions`, `ops::EditionFixMode`, and the `UserIntent::Check { test }` compile intent used to drive diagnostics.

## Control flow
`exec` builds a workspace manually from the root manifest to avoid certain workspace option interactions, creates compile options in check mode, broadens target selection for edition fixes when needed, builds `FixOptions`, and dispatches either `ops::fix_edition` or `ops::fix`.

## Dependencies
The file depends on `cargo::ops`, `cargo::core::Workspace`, and shared compile-option helpers. It also consults `gctx.cli_unstable().fix_edition` and `honor_rust_version` to align the resolver with CLI behavior.

## Integration points
This command sits between diagnostics production and code rewriting. It integrates with workspace resolution, target filtering, VCS-state policy, rustfix diagnostic transport, and unstable edition-fix experimentation.

## Risks
Automatic source rewriting is inherently high-risk, especially around dirty or staged worktrees and `broken-code` mode. The legacy `profile == test` branch and the special “all targets for edition migration” rule are behaviorally important and easy to regress.

## Test/build signals
No inline tests appear here. The strongest signals are successful compile-option construction in check mode, correct target broadening for edition flows, and stable handoff into `ops::fix` or `ops::fix_edition`.
