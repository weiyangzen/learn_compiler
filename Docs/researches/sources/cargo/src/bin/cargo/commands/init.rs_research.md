# Research: sources/cargo/src/bin/cargo/commands/init.rs

## Purpose
This file implements `cargo init`, which creates a new Cargo package inside an existing directory.

## Important APIs/data structures
The primary APIs are `cli()` and `exec`. The important data object is the new-package options structure produced by `args.new_options(gctx)`.

## Control flow
`exec` performs almost no local logic: it converts CLI arguments into new-package options and calls `ops::init`.

## Dependencies
It depends on `cargo::ops` for the actual project initialization workflow and on shared `arg_new_opts`/registry helpers from the command prelude.

## Integration points
This command integrates with Cargo’s package scaffolding logic, registry configuration, and filesystem layout rules, but those behaviors live in `ops::init`, not this wrapper.

## Risks
Local risk is low because the file mostly forwards validated options. Any regressions here would usually come from incorrect clap wiring or option-shape drift relative to `args.new_options`.

## Test/build signals
There are no inline tests. Successful compilation and correct `new_options` generation are the main local signals.
