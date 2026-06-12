# Research: sources/cargo/tests/testsuite/list_availables.rs

## Purpose
This file verifies that many Cargo subcommands give useful "available targets/packages" suggestions when a selector flag is present but missing its required argument. It is a consistency suite for the UX around `--example`, `--bin`, `--test`, `--bench`, `-p/--package`, and `--target`.

## Important APIs and Data Structures
The central helper is `list_availables_test(command, expected)`, which builds both a "full" project containing examples, benches, tests, a binary, and a lockfile, and an "empty" project containing only a library. Snapshot expectations are represented by `ExpectedSnapshots<T>`, `ProjectExpected<T>`, and `SnapshotsBuilder<T>`, which let each command specify which flags should produce full-project or empty-project diagnostics.

## Control Flow
For each selector kind, `list_availables_test` conditionally runs `cargo <command> <flag>` and asserts the missing-argument error plus either a list of discovered names or a `No ... available` fallback. Individual tests reuse that helper across `build`, `check`, `doc`, `fix`, `run`, `test`, `bench`, `install`, `rustdoc`, `rustc`, `pkgid`, `tree`, `clean`, and `update`, varying only the expected selectors supported by each subcommand.

## Dependencies
The file depends on the testsuite prelude, `cargo_test_support::project`, `cargo_test_support::str`, and `snapbox::IntoData`. It also depends on Cargo's per-command argument parser and target discovery logic, since not every command supports every selector.

## Integration Points
This suite ties Clap-style missing-argument handling to Cargo's package/target discovery layer. The package cases also integrate with workspace-member detection, while the `--target` cases confirm that unsupported architecture values still route users toward the target listing mechanism.

## Risks
Because the file asserts user-facing copy for many commands, any change in phrasing or target naming will fan out across many snapshots. The helper intentionally duplicates behavior across commands, so a parser refactor that accidentally changes only one subcommand should be caught here.

## Test/Build Signals
Success signals are status-101 command failures whose stderr contains the expected suggestion block for the relevant command and project shape. There is no compile output here; the suite is purely about CLI diagnostics and discoverability.
