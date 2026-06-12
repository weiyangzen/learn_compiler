# Research: sources/cargo/src/cargo/core/compiler/locking.rs

## Purpose
This module implements fine-grained file locking for individual build units during compilation. It lets Cargo coordinate readers and writers for unit-specific build outputs instead of relying only on coarse target-directory locks.

## Important APIs and Data Structures
`LockManager` owns a `RwLock<HashMap<LockKey, FileLock>>` that caches lock handles by build-unit path. Its public methods are `new`, `lock_shared`, `lock`, `downgrade_to_shared`, and `unlock`. `LockKey` is a lightweight wrapper around the filesystem path for a build-unit lock file and implements `Display` for diagnostics.

## Control Flow
When a unit needs coordination, `lock_shared` derives a `LockKey` from `BuildRunner.files().build_unit_lock(unit)`, records the key in tracing, and either reuses an existing `FileLock` handle or opens a new shared lock file on disk. Later, worker code can call `lock` to upgrade/use exclusive access on the existing handle, `downgrade_to_shared` after write-heavy work is complete, and `unlock` when the unit no longer needs protection. All lookups go through the manager’s in-memory map, and missing keys are treated as logic errors.

## Dependencies
The code depends on `BuildRunner`, `Unit`, `FileLock`, and `Filesystem` from Cargo’s utility layer, plus `RwLock` and `HashMap` from the standard library. It uses `anyhow::bail` for state violations and `tracing::instrument` for observability.

## Integration Points
`job_state.rs` exposes `lock_exclusive` and `downgrade_to_shared` by delegating to this manager, so build jobs use it while executing. The lock-path computation depends on compiler file-layout logic, and the overall feature is meant to complement the coarse directory locks created in `layout.rs`.

## Risks
The API assumes `lock_shared` happens before `lock`, so missing entries become runtime errors rather than fallback lock creation. Semantics also depend on the underlying `FileLock` implementation correctly supporting shared, exclusive, downgrade, and unlock transitions across platforms. Because the manager caches handles, any mismatch between a unit’s computed lock path and the actual build outputs could silently coordinate the wrong resources.

## Test and Build Signals
There are no inline tests. Runtime signals are tracing spans keyed by the lock path and the presence of unit-specific lock files under the build layout when fine-grained locking is enabled.
