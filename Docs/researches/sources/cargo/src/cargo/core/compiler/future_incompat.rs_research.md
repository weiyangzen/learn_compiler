# Research: sources/cargo/src/cargo/core/compiler/future_incompat.rs

## Purpose
This module collects future-incompatibility warnings emitted by rustc, stores recent reports on disk, and renders them back to users through build output or `cargo report future-incompatibilities`. It is Cargo’s persistence and presentation layer for compiler warnings that will become hard errors in later Rust releases.

## Important APIs and Data Structures
`FutureIncompatReport`, `FutureIncompatReportPackage`, `FutureBreakageItem`, and `Diagnostic` mirror the JSON structure rustc emits. `OnDiskReports` is the top-level persisted state with a schema `version`, rotating `next_id`, and a bounded list of `OnDiskReport` entries. The main APIs are `OnDiskReports::save_report`, `load`, `last_id`, and `get_report`, plus the module-level `render_report`, `get_updates`, and `save_and_display_report`.

## Control Flow
During compilation, worker jobs send future-incompat items back to the main job queue. At the end of a build, `save_and_display_report` decides whether reporting is needed, loads existing on-disk reports if available, renders current per-package diagnostics into stable `BTreeMap` output, chooses or reuses a report ID, optionally queries registries for newer dependency versions, constructs suggestion text, and persists the result through `OnDiskReports::save_report`. Display behavior then depends on CLI/config flags: it either prints the detailed suggestions immediately or emits a note pointing users to the stored report ID. Later, `cargo report future-incompatibilities` uses `OnDiskReports::load` and `get_report` to fetch either the entire report or a single package’s section.

## Dependencies
The module depends on `BuildContext`, `Workspace`, package metadata, registry source loading through `SourceConfigMap`, async version queries via `FuturesUnordered`, build-dir file locking/open helpers, `serde_json`, and Cargo shell/report utilities. It also uses `CacheLockMode::DownloadExclusive` to safely query registry data when generating update suggestions.

## Integration Points
`job_queue/mod.rs` accumulates `FutureBreakageItem`s and passes them here once the build completes successfully. This module integrates with rustc’s JSON diagnostic schema, workspace/build directory storage, manifest metadata for repository URLs, and the CLI path `cargo report future-incompatibilities`.

## Risks
The on-disk schema is versioned but currently hard-fails when reading a newer schema, so upgrades are one-way. Registry update suggestions are explicitly best-effort and silently degrade on errors. Only the five most recent reports are retained, which bounds storage but can evict older sessions. The structures intentionally copy compiler-side JSON layouts, so upstream rustc format changes can break deserialization if Cargo is not updated in step.

## Test and Build Signals
No inline tests are present in this file. Build-time signals include creation of `.future-incompat-report.json`, warning/note output at the end of builds, and stable report IDs that can be retrieved later through `cargo report future-incompatibilities`.
