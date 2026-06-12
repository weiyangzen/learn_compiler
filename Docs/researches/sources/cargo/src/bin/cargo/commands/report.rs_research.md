# Research: sources/cargo/src/bin/cargo/commands/report.rs

## Purpose
This file implements `cargo report` and its reporting subcommands for future incompatibilities, timings, session history, and rebuild reasons.

## Important APIs/data structures
Key APIs are `cli()`, `exec`, `report_future_incompatibilities`, `timings_opts`, `sessions_opts`, and `rebuilds_opts`. Important structures include `OnDiskReports`, `ReportTimingsOptions`, `ReportSessionsOptions`, and `ReportRebuildsOptions`.

## Control flow
`exec` dispatches on the chosen subcommand. Future-incompatibility reports load workspace-bound on-disk reports and print the chosen entry, while the timings, sessions, and rebuilds branches are unstable-gated and then delegate to the corresponding `cargo::ops` report function with parsed option structs.

## Dependencies
It depends on `cargo::ops`, future-incompat report storage in `cargo::core::compiler::future_incompat`, workspace helpers, and terminal output helpers like `drop_println!`.

## Integration points
This file bridges user-facing reporting commands to Cargo’s persisted build-analysis artifacts. The unstable report branches optionally load a workspace but tolerate missing/invalid manifests by passing `Option<&Workspace>` into downstream ops.

## Risks
Report IDs, persisted on-disk state, and unstable build-analysis features are the main risk areas. The command also mixes stable and unstable report families, so gating and output expectations must stay aligned with how reports are actually produced elsewhere.

## Test/build signals
No inline tests appear here. The main local signals are explicit unstable gating, typed option parsing, and correct loading/printing of persisted future-incompatibility reports.
