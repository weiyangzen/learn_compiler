# Research: sources/cargo/src/bin/cargo/commands/generate_lockfile.rs

## Purpose
This file implements `cargo generate-lockfile`, including optional unstable publish-time filtering for registry package resolution.

## Important APIs/data structures
The main APIs are `cli()`, `datetime_completer`, and `exec`. The most important values are the `publish-time` string, parsed publication timestamp, and workspace state updated via `set_resolve_publish_time`.

## Control flow
`exec` loads the workspace, optionally parses `--publish-time` behind an unstable gate, applies the publish-time filter to the workspace resolver, and then calls `ops::generate_lockfile`. The completer offers timestamp suggestions for shell completion.

## Dependencies
It depends on `cargo::ops`, `cargo_util_schemas::index::parse_pubtime`, and `jiff` time types for completion support. Shared manifest-path and rust-version-ignore helpers come from the command prelude.

## Integration points
This command integrates with workspace resolution and lockfile generation rather than compilation. The unstable publish-time option affects which registry releases are considered when the lockfile is produced.

## Risks
Publish-time filtering can significantly change dependency resolution and is therefore unstable-gated. Completion behavior is convenience-only, but the resolver mutation has real reproducibility implications.

## Test/build signals
There are no local tests. Structural signals include the typed timestamp parser, the explicit stability gate for `--publish-time`, and the workspace-level resolver mutation before lockfile generation.
