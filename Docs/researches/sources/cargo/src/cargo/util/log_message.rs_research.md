# Research: sources/cargo/src/cargo/util/log_message.rs

## Purpose
This module defines the structured event schema for Cargo build-analysis logging.

## Important APIs/Data Structures
- `LogMessage` is a tagged serde enum covering build lifecycle, dependency resolution, unit graph registration, unit execution, section timing, and fingerprint outcomes.
- `Target { name, kind }` is a compact serializable target descriptor.
- `FingerprintStatus` encodes `New`, `Dirty`, or `Fresh`.
- `LogMessage::write_json_log` writes newline-delimited JSON entries with a run ID and timestamp.

## Control Flow
- Callers construct a specific `LogMessage` variant and pass it to `write_json_log`.
- `write_json_log` wraps the message in a `LogEntry { run_id, timestamp, msg }` and writes one JSON object per line.
- `impl From<&crate::core::Target> for Target` maps Cargo internal target kinds into stable output strings.

## Dependencies
- Uses `serde`, `jiff::Timestamp`, `cargo_util_schemas::core::PackageIdSpec`, and several `crate::core::compiler` types.

## Integration Points
- `logger.rs` persists these messages to disk or retains them in memory for legacy timing reports.
- The JSON schema is intended for downstream `cargo report` style tooling.

## Risks
- The serialized shape is effectively an external interface; changing variant names or fields has compatibility impact.
- `TargetKind` mapping deliberately compresses internal variants into a smaller public vocabulary.

## Test/Build Signals
This file has no local tests. Its build signal is serde-derivation success and downstream logger/report consumers compiling against the schema.
