# Research: sources/cargo/src/cargo/core/compiler/fingerprint/dirty_reason.rs

## Purpose
This file turns fingerprint mismatches into user-facing explanations. It defines the structured `DirtyReason` enum used by fingerprint comparison and provides formatting logic that explains, at verbose build time, why Cargo decided a unit is dirty and must be rebuilt.

## Important APIs and Data Structures
`DirtyReason` is the core data structure. Its variants cover hash-level changes such as `RustcChanged`, `FeaturesChanged`, and `ProfileConfigurationChanged`, plus filesystem-driven cases through `FsStatusOutdated(FsStatus)`. `ShellExt::dirty_because` centralizes `Shell.status("Dirty", ...)` emission. `FileTimeDiff` and `After` are helper formatters that turn `FileTime` deltas into readable elapsed-time descriptions. `present_to` is the main rendering API and `is_fresh_build` is a small classifier used elsewhere to suppress noisy logs for first builds.

## Control Flow
The normal path starts in `Fingerprint::compare` in the parent module, which constructs a `DirtyReason`. Later, the job queue calls `DirtyReason::present_to` when it wants to explain a dirty unit. `present_to` matches every enum variant and maps it either to a short static explanation or to a richer message derived from `StaleItem`, `FsStatus`, dependency lookup data, or old/new values embedded in the reason. Filesystem-driven explanations are expanded deeply, for example distinguishing missing files, changed checksums, changed environment variables, or rebuilt dependencies.

## Dependencies
The module imports the parent fingerprint module with `super::*`, so it depends on types such as `FsStatus`, `StaleItem`, `Unit`, `PathBuf`, and `FileTime`. It also uses `UnitIndex` to point at dependency units, `cargo_util_terminal::Shell` for output, `serde` for serialized logging, and `jiff::SignedDuration` for human-readable time differences.

## Integration Points
This file is tightly coupled to `fingerprint/mod.rs`: every variant corresponds to a comparison or filesystem check performed there. It also integrates with `job_queue/mod.rs`, where `note_working_on` calls `present_to` for verbose status output. The serialized form matters to logging and external diagnostics because `DirtyReason` derives `Serialize` and `Deserialize` with an explicit tagged schema.

## Risks
The file must stay synchronized with the comparison logic in `Fingerprint::compare`; if new dirty causes are added elsewhere but not surfaced here, users get weaker explanations or hit `NothingObvious`. Dependency-name rendering relies on the `index_to_unit` map, so missing entries degrade message quality. Time-delta rendering is intentionally approximate and may still be confusing on coarse or unusual filesystems.

## Test and Build Signals
This file includes inline schema tests under `#[cfg(test)]` that assert the JSON encoding for representative `DirtyReason` variants. At runtime, its main signal is verbose shell output emitted during dirty builds, and its serialized payload is used by Cargo’s fingerprint logging/debug flows.
