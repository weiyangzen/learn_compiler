# Research: sources/cargo/src/bin/cargo/commands/help.rs

## Purpose
This file implements `cargo help`, including alias-aware lookup, builtin nested-command resolution, dash-joined completion, embedded manpage extraction, and fallback to internal or external `--help` execution.

## Important APIs/data structures
Important APIs are `exec`, `try_help`, `extract_man`, `write_and_spawn`, `find_builtin_cmd`, `find_builtin_cmd_dash_joined`, and `get_completion_candidates`. `FindError` models the two main lookup failure modes.

## Control flow
`exec` collects command tokens, expands single-token aliases when appropriate, resolves builtin command paths, and then prefers embedded man/text help if available. If no bundled page exists, it re-executes Cargo internally for builtin help or dispatches to an external subcommand with `--help`.

## Dependencies
The file depends on alias resolution from `main.rs`, builtin command registration from `commands::builtin()`, compressed manpage assets via `include_bytes!`, and process/environment helpers such as `resolve_executable`, `tempfile`, `tar`, and `flate2`.

## Integration points
It is tightly coupled to the builtin command tree and to external `cargo-*` discovery. It also integrates with shell completion by flattening nested builtin command names into dash-joined candidates.

## Risks
Help lookup has several precedence rules: alias passthrough versus alias display, builtin nested commands versus dash-joined commands, and manpage extraction versus process fallback. Cross-platform pager behavior and temp-file execution can also be a source of subtle bugs.

## Test/build signals
No local tests appear here, but the file has strong static structure through typed lookup helpers and explicit fallback branches. Runtime validation depends on embedded man archive generation, pager availability, and consistent command-tree registration.
