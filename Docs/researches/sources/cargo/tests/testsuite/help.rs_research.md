# Research: sources/cargo/tests/testsuite/help.rs

## Purpose
This file specifies Cargo's `help` command behavior for built-in commands, external subcommands, manpage viewers, temporary man-file naming, and command aliases. It ensures help rendering chooses the right data source and forwards requests appropriately.

## Important APIs/data structures
The key helpers are `help_with_man`, `help_with_man_and_path`, and `help_with_stdout_and_path`. `help_with_man` compiles a fake viewer program named `man`, `less`, or `more` that prints a marker to stderr and dumps the file it is asked to open. `help_with_man_and_path` reads the expected contents from either `src/etc/man/cargo-<subcommand>.1` or `src/doc/man/generated_txt/cargo-<subcommand>.txt`, then compares Cargo's stdout/stderr against those contents.

The file also uses `cargo_process()` directly rather than a project fixture for most tests, because the subject is top-level CLI behavior instead of package execution.

## Control flow
`help()` first checks basic invocations like empty command, `help`, `-h`, and subcommand help aliases. `help_external_subcommand()` publishes and installs a fake `cargo-fake-help` package, then verifies `cargo help fake-help` forwards `--help` to the installed subcommand.

The middle of the file tests viewer selection. `help_man()` confirms Cargo will use `man`, `less`, or `more` if present in `PATH`, and fall back to direct stdout output if none are available. `help_man_temp_file_extension()` specifically checks that the temporary manpage path passed to `man` ends in `.1`.

Finally, `help_alias()` verifies alias resolution. It covers a built-in short alias (`b`), an empty alias that should still error as an unknown command, a simple alias that resolves to a subcommand and therefore shows that subcommand's manpage, and a complex alias with arguments that prints the alias expansion text instead of a manpage.

## Dependencies
The module uses std fs/path/string utilities, Cargo's test prelude, `cargo_process`, and test-support helpers for package publishing, manifests, path lookup, and temporary project construction. It also depends on repository documentation assets under `src/etc/man` and `src/doc/man/generated_txt`.

## Integration points
This file binds together CLI parsing, alias resolution from `.cargo/config.toml`, subcommand discovery via installed `cargo-*` executables, and documentation asset lookup. The fake viewer binaries also test how Cargo shells out to pager/man-style programs and what file path it passes to them.

## Risks
The tests assume specific documentation files exist and that their contents are authoritative. Any change to generated manpage text or where Cargo sources help output would affect snapshots. Viewer selection is `PATH`-sensitive, and alias behavior relies on exact distinctions between empty aliases, simple subcommand aliases, and argument-bearing aliases.

## Test/build signals
Signals are direct process outputs: exact stdout for rendered help text, exact stderr for custom viewer markers or unknown-command diagnostics, and successful installation/execution of a synthetic `cargo-*` subcommand. Passing tests prove that `cargo help` resolves commands correctly and chooses the expected display mechanism.
