# Research: sources/cargo/credential/cargo-credential-1password/Cargo.toml

## Purpose
Defines the published `cargo-credential-1password` helper that stores Cargo registry tokens in a 1Password vault.

## Important APIs/Data Structures
The manifest highlights its role as a credential-process binary by depending on `cargo-credential`, `serde`, and `serde_json`. The package metadata also frames it as an experimental integration.

## Control Flow
Build-time flow creates a CLI binary that speaks Cargo's credential protocol and shells out to the `op` command-line tool.

## Dependencies
Depends on `cargo-credential`, `serde` with derive support, and `serde_json`, along with workspace-level package metadata.

## Integration Points
The helper sits on top of the generic `cargo-credential` library and uses JSON serialization to talk to 1Password's CLI output.

## Risks
This crate depends operationally on external 1Password CLI behavior, so the manifest alone cannot guarantee runtime compatibility. As a published helper, versioning matters more than for internal xtasks.

## Test/Build Signals
Workspace lint inheritance and the published package metadata are the primary build signals. The dependency set clearly indicates protocol + JSON-driven external integration.
