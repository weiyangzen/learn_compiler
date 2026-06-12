# Research: sources/cargo/src/bin/cargo/commands/locate_project.rs

## Purpose
This file implements `cargo locate-project`, which reports the current manifest path or workspace-root manifest path in JSON or plain text.

## Important APIs/data structures
The important pieces are `ProjectLocation`, `WhatToFind`, `MessageFormat`, and `exec`. `ProjectLocation` is the serialized output shape for JSON mode.

## Control flow
`exec` decides whether to locate the current manifest or the workspace root, tries a fast-path workspace membership check before falling back to full workspace loading, converts the resulting path to Unicode, and prints JSON or plain text according to `MessageFormat`.

## Dependencies
It depends on workspace/root-manifest helpers from `command_prelude`, `cargo::core::find_workspace_root_with_membership_check`, `serde::Serialize`, and basic error handling from `anyhow`.

## Integration points
The command integrates with workspace discovery logic and shells/tools that consume manifest paths programmatically. The fast-path membership check is an optimization point that avoids full workspace loading when possible.

## Risks
Unicode conversion is a deliberate failure point for non-Unicode paths. The split between fast-path workspace detection and full workspace loading means behavioral consistency matters; a mismatch could return false workspace roots or mask workspace-load errors.

## Test/build signals
No local tests are present. The main signals are typed output serialization and the explicit fallback from membership check to full workspace loading.
