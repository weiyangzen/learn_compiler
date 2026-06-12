# Research: sources/cargo/src/cargo/util/machine_message.rs

## Purpose
This module defines machine-readable JSON message payloads emitted by Cargo for compiler messages, artifacts, build scripts, and final build status.

## Important APIs/Data Structures
- `trait Message` requires `reason()` and provides `to_json_string()`.
- `FromCompiler`, `Artifact`, `BuildScript`, and `BuildFinished` are the concrete message types.
- `ArtifactProfile` and `ArtifactDebuginfo` preserve compatibility details for artifact metadata.

## Control Flow
- `Message::to_json_string` wraps any serializable message in a `{ reason, ...flattened fields... }` object and serializes it with `serde_json`.
- Each concrete type supplies its own stable `reason` string via the trait.

## Dependencies
- Uses `serde`, `serde_json::value::RawValue`, `cargo_util_schemas::core::PackageIdSpec`, and `crate::core::Target`.

## Integration Points
- This schema is consumed by Cargo's machine-readable output modes and external tools that parse Cargo stdout.
- `Target` comes from the broader Cargo core model rather than the logging-specific wrapper in `log_message.rs`.

## Risks
- Output compatibility matters: renaming fields or changing the reason strings can break external consumers.
- The trait unwraps serialization (`serde_json::to_string(...).unwrap()`), so structural serialization failures would panic.

## Test/Build Signals
This file has no local tests. Its main signal is serde compile success and compatibility with downstream consumers.
