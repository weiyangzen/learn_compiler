# Research: sources/cargo/src/bin/cargo/commands/verify_project.rs

## Purpose
This file preserves the deprecated `cargo verify-project` command, which reports manifest validity in a simple JSON shape for compatibility.

## Important APIs/data structures
The key APIs are `cli()` and `exec`. The output data structure is a `HashMap` with either an `"invalid"` or `"success"` key.

## Control flow
`exec` attempts to load the workspace. On failure it prints `{"invalid": "...error..."}` and exits the process with status 1; on success it prints `{"success":"true"}`.

## Dependencies
It depends on workspace loading from the command prelude, JSON output from the shell, `HashMap`, and `std::process::exit`.

## Integration points
This command integrates with older tooling that still expects `verify-project` JSON responses. It is intentionally narrower and more compatibility-oriented than newer metadata/reporting commands.

## Risks
The explicit `process::exit(1)` bypasses normal error propagation, so any caller assuming standard `CliResult` handling will be surprised. Because the command is deprecated, compatibility expectations are its main concern.

## Test/build signals
There are no local tests. The main local signal is whether workspace load success/failure still maps cleanly to the two JSON response shapes.
