# Research: sources/cargo/src/cargo/util/logger.rs

## Purpose
This module implements Cargo's build-analysis logging backend, supporting both persistent JSONL logging and an in-memory log collector for legacy timing workflows.

## Important APIs/Data Structures
- `BuildLogger { run_id, file_logger, in_memory_logger }` is the main public type.
- `FileLogger` owns an `mpsc::Sender<LogMessage>` and a writer thread.
- `InMemoryLogger` stores `Vec<LogMessage>` behind `RefCell`.
- `RunId { timestamp, hash }` uniquely identifies a Cargo invocation.

## Control Flow
- `BuildLogger::maybe_new` decides whether to enable file logging, in-memory logging, or neither based on workspace config and build options.
- `FileLogger::maybe_new` creates `$CARGO_HOME/log/<run_id>.jsonl`, spawns a thread, and serializes every received `LogMessage` via `write_json_log`.
- `BuildLogger::log` clones into in-memory storage if enabled and forwards the original message to the file-logging thread if enabled.
- `Drop for FileLogger` manually drops the sender to close the channel and then joins the writer thread.
- `RunId::new` combines `Timestamp::now()` with `short_hash` of the workspace root, while `FromStr` parses the stable external ID format.

## Dependencies
- Uses `Workspace`, `BuildConfig`, `LogMessage`, `short_hash`, `cargo_util::paths`, and `anyhow::Context`.
- Relies on `jiff` for timestamps and formatting.

## Integration Points
- Re-exported from `util/mod.rs`.
- Consumed by build execution code that wants analysis logs or timing-report-compatible in-memory data.
- The file logger uses `Filesystem::open_rw_exclusive_create` indirectly through the workspace home path object.

## Risks
- `RefCell`-based in-memory storage assumes single-threaded access patterns to the logger object.
- File logging is guarded by both config and the `-Zbuild-analysis` unstable flag; mismatches only produce warnings.
- Losing the writer thread or send failures currently just drop messages.

## Test/Build Signals
This file includes a local `RunId` round-trip test. The rest is validated through build-analysis feature paths and logger thread lifecycle behavior.
