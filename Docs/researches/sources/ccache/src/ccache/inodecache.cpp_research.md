# Research: sources/ccache/src/ccache/inodecache.cpp
## Purpose
Implements a shared-memory, filesystem-backed inode cache that memoizes file hash results keyed by inode/stat identity to avoid re-reading unchanged files.

## Important APIs/Data Structures
- Public behavior: `available`, `get`, `put`, `drop`, `get_path`, `get_hits`, `get_misses`, `get_errors`.
- Internal storage: `Key`, `Entry`, `Bucket`, and `SharedRegion`.
- Concurrency helpers `spin_lock`, `spin_unlock`, bucket-level locking, and `with_bucket`.

## Control Flow
- `initialize` maps an existing cache file or creates a new one, while refusing to operate on unsupported filesystems or dangerously low free-space conditions.
- `hash_inode` builds a key from content mode plus device/inode/mode/mtime/ctime/size, but rejects files newer than `m_min_age` to avoid timestamp-granularity races.
- `get` hashes the inode key, locks the corresponding bucket, searches a small LRU-ordered entry array, promotes hits to the front, and returns stored digest/result flags.
- `put` similarly locks the bucket and inserts a new front entry, shifting older entries back.

## Dependencies
- Depends on `Config`, `Hash`, memory mapping, temporary-file helpers, `DirEntry`, filesystem utilities, platform-specific statfs/Win32 APIs, atomics, and threads.

## Integration Points
- `hashutil.cpp` is the main consumer; it uses the inode cache as a transparent accelerator for source and binary hashing.
- The cache file lives under `config.temporary_dir()` and persists across processes, making it a cross-invocation optimization layer.

## Risks
- Correctness hinges on the `min_age` guard: too small and stale content can be returned for rapidly rewritten files with unchanged inode/stat identity.
- Shared memory plus homemade spin locks are sensitive to crash recovery and stale-owner scenarios; stale locks trigger full cache drop/recreate behavior.
- Filesystem compatibility is whitelist-based, so unsupported or compressed/remote filesystems disable the feature rather than risking corruption.

## Test/Build Signals
- The file is full of compile-time and runtime guards (`INODE_CACHE_SUPPORTED`, filesystem whitelists, version checks, testing env var), indicating extensive platform- and race-oriented test requirements.
- Versioned persistent layout and explicit `k_version` comments signal compatibility tests around cache invalidation.
