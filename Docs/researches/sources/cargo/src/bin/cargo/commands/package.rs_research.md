# Research: sources/cargo/src/bin/cargo/commands/package.rs

## Purpose
This file implements `cargo package`, assembling one or more packages into distributable tarballs and optionally listing packaged contents.

## Important APIs/data structures
The main APIs are `cli()` and `exec`. Important structures are `PackageOpts` and `PackageMessageFormat`, plus the package selection returned by `args.packages_from_flags()`.

## Control flow
`exec` resolves registry/index context and workspace state, rejects embedded workspaces, parses package selection, unstable-gates custom message formatting, constructs `PackageOpts`, and calls `ops::package`.

## Dependencies
It depends on `cargo::ops`, package-format enums, workspace selection helpers, and clap completion utilities for workspace-member candidates.

## Integration points
This command integrates with package verification, metadata checks, target filtering, job configuration, and registry/index context. The `--list` path reuses the same backend but changes output mode rather than performing upload-related work.

## Risks
Packaging correctness is sensitive to workspace shape, dirty worktree policy, lockfile inclusion, and the unstable custom message format. The embedded-workspace rejection is also a notable integration boundary that can break niche setups.

## Test/build signals
There are no local tests. The major local signals are explicit embedded-workspace rejection, unstable gating of `--message-format`, and successful construction of `PackageOpts`.
