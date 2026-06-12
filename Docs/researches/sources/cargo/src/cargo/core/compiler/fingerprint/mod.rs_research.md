# Research: sources/cargo/src/cargo/core/compiler/fingerprint/mod.rs

## Purpose
This module is Cargo’s rebuild-detection engine. It computes fingerprints for compiler units, persists them under the build directory, compares current state against prior builds, and decides whether a unit is fresh or dirty before the job queue executes work.

## Important APIs and Data Structures
`prepare_target` is the main entry point: it calculates a unit fingerprint, compares it to the on-disk version, and returns either a fresh no-op `Job` or a dirty `Job` that will eventually update persisted state. `Fingerprint` stores the hashed rebuild inputs: toolchain, profile, features, path, dependency fingerprints, local inputs, rustflags, config, compile kind, filesystem status, and expected outputs. `DepFingerprint` propagates dependency freshness through the graph. `LocalFingerprint` models direct inputs such as dep-info files, `rerun-if-changed` paths, and `rerun-if-env-changed` variables. `FsStatus` and `StaleItem` capture dynamic filesystem staleness that cannot be safely reduced to the pure fingerprint hash. Other critical helpers are `calculate`, `calculate_normal`, `calculate_run_custom_build`, `write_fingerprint`, `compare_old_fingerprint`, `prepare_init`, `dep_info_loc`, `pkg_fingerprint`, and `find_stale_file`.

## Control Flow
`prepare_target` begins by calling `calculate`, which memoizes fingerprints in `BuildRunner` and dispatches to either `calculate_normal` or `calculate_run_custom_build`. Those routines recursively collect dependency fingerprints, assemble local-fingerprint rules, gather output files, and hash configuration state. After construction, `check_filesystem` updates `Fingerprint::fs_status` by probing current files, dep-info contents, and environment variables. `compare_old_fingerprint` then reads the short hash and, on mismatch, the JSON sidecar to produce either `Fresh` or a detailed `DirtyReason`. A fresh result returns `Job::new_fresh()`. A dirty result verifies the package source, clears possibly corrupt old fingerprint artifacts, and prepares follow-up work to rewrite the fingerprint only after the real compilation succeeds. Build scripts take a separate path: old-style scripts fall back to package-level precalculated fingerprints, while new-style scripts translate stored `rerun-if-*` output into `LocalFingerprint` entries.

## Dependencies
The module depends on `BuildRunner`, `BuildContext`, `Unit`, `Work`, and `Job` from the compiler pipeline; `dep_info` helpers for parsing and translating rustc dependency info; `custom_build::BuildDeps` for build-script rerun metadata; `Package` and source verification for source integrity checks; `filetime`, `serde`, and Cargo utility hashing/path helpers; and the unstable CLI/config state exposed through `GlobalContext`.

## Integration Points
This module sits between unit planning and execution. The job queue consumes the `Job` produced by `prepare_target`. Build scripts feed it previous execution metadata through `BuildDeps`, and rustdoc-specific handling is delegated to `RustdocFingerprint`. It also integrates with source backends via `source.verify` and `source.fingerprint`, with logging through `LogMessage::UnitFingerprint`, and with the target/build directory layout through fingerprint paths and dep-info locations.

## Risks
The module’s own docs call out several edge cases: mtime precision, Docker cache behavior, HFS/NFS oddities, and the fact that fingerprinting is intentionally incomplete. The old build-script path that hashes a package-wide precalculated value is explicitly described as buggy and sensitive to filesystem mtimes. The `force` flag only dirties one unit and does not propagate transitively, which can surprise callers. Correctness also depends on never hashing unstable absolute paths or mtimes directly, so regressions in path normalization or local fingerprint generation can cause unnecessary rebuilds or missed rebuilds.

## Test and Build Signals
The strongest built-in signals are the persisted short hash plus JSON sidecar in `.fingerprint`, trace/debug logs around dirty detection, and the `debug_assert` round-trip that re-deserializes JSON and checks the hash in debug builds. There are no inline unit tests in this file, so most validation appears to come from higher-level Cargo rebuild tests and live build behavior.
