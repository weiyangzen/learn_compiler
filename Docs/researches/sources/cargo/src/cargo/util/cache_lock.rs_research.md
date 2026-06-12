# Research: sources/cargo/src/cargo/util/cache_lock.rs

## Purpose
This file implements process-wide coordination for Cargo’s shared package/index cache. It provides recursive lock management over two lock files so multiple Cargo processes can safely coexist while resolving, downloading, building, or mutating cached contents.

## Important APIs/Data Structures
- `CacheLockMode` defines three modes: `DownloadExclusive`, `Shared`, and `MutateExclusive`.
- `RecursiveLock` wraps an optional file lock plus recursive acquisition count and exclusivity mode.
- `CacheState` owns the two underlying locks: `.package-cache` and `.package-cache-mutate`.
- `CacheLocker` is the public lock manager embedded in `GlobalContext`.
- `CacheLock<'lock>` is the RAII guard released on drop.

## Control Flow
- `RecursiveLock` supports blocking and nonblocking shared/exclusive acquisition, increments recursively on reentry, and drops the underlying file lock when the count reaches zero.
- Exclusive acquisition falls back to a shared lock on read-only filesystems so Cargo can still proceed in best-effort mode when it only needs coordination.
- `CacheState::lock` enforces the global ordering rules: shared uses the mutate lock in shared mode, download uses the cache lock exclusively, and mutate-exclusive acquires mutate first and then cache.
- `CacheState::lock` explicitly panics on the deadlock-prone pattern of acquiring a shared lock while already holding a download-exclusive lock.
- `CacheLocker::lock` and `try_lock` wrap `CacheState::lock` under a `Mutex`, while `is_locked` checks only locks held by this process.
- `CacheLock::drop` decrements the relevant recursive counts in reverse to release held locks.

## Dependencies
- Depends on `FileLock`, `GlobalContext`, and Cargo’s home-directory lock file helpers.
- Uses `std::sync::Mutex` for in-process serialization and `anyhow` for error context.
- On Unix, `maybe_readonly` inspects `libc::EROFS`; elsewhere it uses permission-denied heuristics.

## Integration Points
- Higher-level Cargo code acquires locks through `GlobalContext`, while lower-level cache users call `assert_package_cache_locked`.
- Registry backends and cache writers rely on `DownloadExclusive` for index/tarball/cache writes.
- Source-cache garbage collection or destructive mutation paths depend on `MutateExclusive`.
- Build/read paths are expected to use `Shared` to coordinate with cache mutation.

## Risks
- The locking rules intentionally panic on unsupported upgrade/order patterns; misuse by callers becomes a hard failure.
- Best-effort fallback on read-only filesystems trades strict coordination for usability.
- The scheme assumes a single `CacheLocker` per process; multiple independent lockers could violate ordering guarantees.
- Older Cargo versions do not participate fully in the newer shared/mutate model, so cross-version coordination remains imperfect.

## Test/Build Signals
- The extensive module-level contract and deadlock-prevention rules indicate tests should cover recursive acquisition, nonblocking behavior, downgrade/upgrade constraints, and read-only fallback.
- Failures here tend to surface as hangs, panics, or cross-process cache corruption rather than simple functional mismatches.
- Because many registry/cache modules call `assert_package_cache_locked`, this file is foundational infrastructure.
