# Research: sources/cargo/src/bin/cargo/commands/mod.rs

## Purpose
This module is the builtin command registry for the Cargo CLI. It enumerates every builtin subcommand module and maps command names to the corresponding `exec` function.

## Important APIs/data structures
`builtin() -> Vec<Command>` constructs the clap subcommand list. `pub type Exec = fn(&mut GlobalContext, &ArgMatches) -> CliResult` defines the dispatch signature, and `builtin_exec(cmd)` is the string-to-function router.

## Control flow
At startup, callers use `builtin()` to attach subcommands to the top-level clap command. During execution, `builtin_exec` matches a resolved subcommand name and returns the function pointer that `cli.rs` later invokes.

## Dependencies
The file depends on clap types re-exported by `command_prelude` and on every per-command module it declares. It is intentionally thin and delegates all real behavior to sibling modules.

## Integration points
`cli.rs`, `help.rs`, and `main.rs` all depend on this registry for builtin discovery, completion, and dispatch. Adding or removing a builtin command requires updating this file so both clap wiring and runtime execution stay consistent.

## Risks
The command list and the dispatch table must remain synchronized by hand. A mismatch would compile in some cases but produce missing help entries or runtime dispatch failures.

## Test/build signals
There are no inline tests here; the main signal is whether the crate still compiles and every builtin command appears in help/list output. This file is structurally important because many CLI paths iterate its command vector.
