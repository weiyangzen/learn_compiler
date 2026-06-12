# Research: sources/cargo/rustfmt.toml

## Purpose
Sets the rustfmt style edition for the Cargo workspace.

## Important APIs/Data Structures
The only configured key is `style_edition = "2024"`, which tells rustfmt which formatting-style ruleset to apply.

## Control Flow
There is no runtime logic. External formatting tools read this file during `rustfmt` runs to decide how to format workspace Rust code.

## Dependencies
Consumed by `rustfmt`.

## Integration Points
This file affects formatting-sensitive tooling and tests, including utilities like `semver-check` that call `rustfmt --check` on generated sources.

## Risks
Changing the style edition can create large formatting churn and potentially affect tests that assert exact text. Toolchains without compatible rustfmt support may also fail formatting checks.

## Test/Build Signals
The single setting is itself the build signal: formatting behavior across the workspace is expected to follow Rust 2024 style rules.
