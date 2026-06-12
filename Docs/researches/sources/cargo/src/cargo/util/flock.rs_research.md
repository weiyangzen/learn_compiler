# Research: sources/cargo/src/cargo/util/flock.rs

## Purpose
This module provides Cargo's filesystem locking abstraction. It wraps OS file locks in `FileLock` and exposes `Filesystem` as a root-scoped helper for opening files under shared or exclusive locking with user-facing blocking messages.

## Important APIs/Data Structures
- `FileLock { f, path }` owns a file handle plus its locked path and implements `Read`, `Write`, and `Seek`.
- `Filesystem { root }` represents a lock-aware directory root and offers `open_rw_exclusive_create`, `open_ro_shared`, `open_ro_shared_create`, and non-blocking `try_*` variants.
- `is_on_nfs_mount` and `error_unsupported` are platform-specific helpers used to decide when locking should be skipped.

## Control Flow
- `Filesystem::open` resolves the target path under `root`, optionally creates parent directories, and returns the raw `File`.
- Lock acquisition starts with `try_acquire`; if contention occurs, `acquire` emits a shell status message and falls back to blocking lock APIs.
- On Linux NFS mounts, `try_acquire` avoids calling `flock` at all because NFS locking can hang indefinitely even in non-blocking mode.
- Unsupported-locking errors are treated as success so Cargo can continue on filesystems that do not implement file locking.
- `FileLock::drop` unlocks the file, while helpers like `rename` and `remove_siblings` let callers maintain or clean locked state safely.

## Dependencies
- Uses `std::fs` locking primitives, `cargo_util::paths`, and `anyhow::Context`.
- Reports blocking through `GlobalContext` and `style`.
- Uses `libc` or `windows_sys` paths for platform-specific lock capability detection.

## Integration Points
- Re-exported from `util/mod.rs` as a core utility type.
- Used anywhere Cargo wants cross-process coordination around caches, logs, registries, or generated files.
- The graceful fallback behavior matters to modules like `sqlite.rs` that may rely on an outer file lock.

## Risks
- On unsupported filesystems, Cargo proceeds without a real lock, so concurrent writers are still possible.
- Unix locks are advisory, while Windows locks are mandatory; behavior differs across platforms.
- `as_path_unlocked` and `into_path_unlocked` intentionally bypass lock discipline and must be used carefully.
- NFS detection only has a Linux implementation; other platforms fall back to no special detection.

## Test/Build Signals
This file has no local tests. Build confidence comes from heavy downstream use and the platform-specific compile branches for Unix, Windows, and Linux NFS detection.
