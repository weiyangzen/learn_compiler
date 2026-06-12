# Research: sources/cargo/src/cargo/ops/cargo_report/sessions.rs

## Purpose
Implements `cargo report sessions`, listing recorded build-analysis session IDs, optionally scoped to the current workspace.

## Important APIs/Data Structures
- `ReportSessionsOptions` currently exposes only `limit`.
- `report_sessions` is the single public entry point.

## Control Flow
The function optionally derives a workspace-shaped `RunId` prefix via `BuildLogger::generate_run_id`, streams candidate log files from `list_log_files`, filters them to matching workspace sessions when applicable, takes `limit + 1` items to detect truncation, and prints the newest matching run IDs. If there are no matching sessions it emits a structured error report that tells the user to rerun builds with `-Z build-analysis`.

## Dependencies
- Shared session discovery helper `list_log_files`.
- `BuildLogger` for workspace-specific run ID matching.
- Terminal reporting primitives for empty-state diagnostics.

## Integration Points
- Provides the discovery command used by `cargo report rebuilds` and `cargo report timings` when users need an explicit session ID.
- Depends on the log directory conventions established by Cargo’s build logger.

## Risks
- Workspace filtering relies on `RunId::same_workspace`, so any change in run ID encoding would affect visible session grouping.
- The command is display-oriented and does not expose richer metadata such as timestamps beyond what is encoded in the ID string.

## Test/Build Signals
The main signal is the presence of `.jsonl` logs under Cargo’s log directory. The truncation path is deliberate and user-visible through the `--limit` hint.
