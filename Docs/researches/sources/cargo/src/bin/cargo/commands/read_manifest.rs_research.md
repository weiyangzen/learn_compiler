# Research: sources/cargo/src/bin/cargo/commands/read_manifest.rs

## Purpose
This file preserves the deprecated `cargo read-manifest` command and directs users toward `cargo metadata --no-deps`.

## Important APIs/data structures
The main APIs are `cli()` and `exec`. The output path uses `ws.current()?.serialized(...)` to produce a JSON representation of the current package manifest.

## Control flow
`exec` loads the workspace, serializes the current package manifest using the workspace’s unstable-feature state, and prints JSON.

## Dependencies
It depends on workspace loading from the command prelude and on manifest serialization support in Cargo’s package/workspace types.

## Integration points
The command integrates with Cargo’s manifest model and shell JSON output, but it exists mainly as a deprecated compatibility shim rather than a preferred tooling surface.

## Risks
Because it is deprecated, the main risk is compatibility drift between this output and newer `cargo metadata` expectations. It also inherits any limitations of serializing the current package only.

## Test/build signals
No inline tests are present. The local signal is simply that workspace loading and manifest serialization still work under deprecated command wiring.
