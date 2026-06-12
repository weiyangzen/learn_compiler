# Research: sources/cargo/src/bin/cargo/commands/metadata.rs

## Purpose
This file implements `cargo metadata`, producing machine-readable dependency and package information for tools.

## Important APIs/data structures
Key APIs are `cli()` and `exec`. `OutputMetadataOptions` is the central structure, carrying feature selection, `no_deps`, platform filtering, and the format version.

## Control flow
`exec` loads the workspace, determines the format version with a warning if omitted, constructs `OutputMetadataOptions`, runs `ops::output_metadata`, and prints the result as JSON.

## Dependencies
It depends on `cargo::ops::{self, OutputMetadataOptions}`, JSON printing from the shell, and standard workspace/feature parsing helpers from `command_prelude`.

## Integration points
This command is a primary machine interface into Cargo. It integrates with workspace resolution, feature resolution, and target-platform filtering, and its JSON output is intended for downstream tooling rather than humans.

## Risks
Output compatibility is a central concern, which is why the file warns when `--format-version` is omitted. Platform filtering and `--no-deps` also materially affect consumers that assume a complete graph.

## Test/build signals
There are no local tests here. The strongest signals are typed option construction, explicit JSON output, and the compatibility warning for unspecified format version.
