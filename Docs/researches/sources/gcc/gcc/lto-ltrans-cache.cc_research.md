# Research: sources/gcc/gcc/lto-ltrans-cache.cc

## Purpose
`lto-ltrans-cache.cc` implements a filesystem-backed cache for LTRANS input/output file pairs. It deduplicates equivalent inputs by checksum and file-content comparison, persists cache metadata, and prunes old entries with lock-based coordination across processes.

## Important APIs/Data Structures
- `ltrans_file_cache::item`: stores full input/output paths, the input checksum, a `last_used` counter, and a per-item `lockfile` used while outputs are materialized.
- `file_checksum`: computes a 32-byte checksum using `sha1_stream`, falling back to `NULL_CHECKSUM` on failure.
- `files_identical`: verifies that two paths are byte-identical, using `mmap` when available and chunked reads otherwise.
- Cache lifecycle: constructor/destructor, `load_cache`, `save_cache`, `cleanup`.
- Mutation/query operations: `add_to_cache`, `get_item`, `try_prune`, `prune`, and internal helpers `add_item`, `create_item`, `filename_cachedata`, `read_cache_item`, `write_cache_item`.
- Internal indexing uses `std::vector<item*> items`, `std::map<checksum_t, item*> map_checksum`, and `std::map<std::string, item*> map_input`.

## Control Flow
Construction initializes directory/prefix state and creates two lock files: `creation_lock` for concurrent-safe insertion and `deletion_lock` for prune operations. `load_cache` clears current in-memory state, reads serialized entries from `cachedata`, sorts them by `last_used`, and renormalizes use counters so the cache can keep aging entries monotonically.

`add_to_cache` is the main hot path. It computes the incoming file's checksum, checks for a matching cached checksum, and then verifies exact identity with `files_identical`. On a hit it deletes the incoming file and returns the existing cache item after refreshing `last_used`. On a miss it allocates a new numbered filename pair, inserts the item into all maps, renames the input file into the cache directory, and returns the new item for later output generation.

Pruning is intentionally best-effort. `try_prune` acquires the deletion lock only if uncontended, then `prune` reloads cache metadata, drops oldest or incomplete entries when the cache size exceeds `soft_cache_size`, removes their files from disk, and rewrites `cachedata`. `cleanup` deletes all in-memory items and resets maps/counters to constructor state.

## Dependencies
- Uses GCC portability and allocation utilities from `config.h` and `system.h`.
- Depends on `sha1.h` for checksums and `lockfile.h` for interprocess synchronization.
- Uses standard C++ containers enabled through GCC's `INCLUDE_*` defines.
- Filesystem integration relies on POSIX APIs such as `fopen`, `rename`, `unlink`, `access`, `stat`, `open`, and optional `mmap`.

## Integration Points
- Intended to be used by the LTO/LTRANS driver layer that wants to reuse previously generated translation outputs for identical inputs.
- The cache format is a simple binary metadata file plus named input/output payloads in a cache directory, so external cleanup or corruption directly affects cache behavior.
- Per-item locks allow a producer to create the output after the input has already been moved into cache storage.

## Risks
- The checksum typedef is 32 bytes wide while the helper is named `sha1_stream`; that implies a GCC-specific digest API contract and is worth treating carefully when changing checksum code.
- Cache coherence depends on callers obeying lock discipline documented in the header comments. `load_cache`, `save_cache`, and `add_to_cache` are not internally synchronized.
- `NULL_CHECKSUM` is used on checksum failure, so correctness falls back to exact file comparison; if many failures occur, map collisions can increase overhead.
- The cache silently ignores failed `rename`, `unlink`, or metadata rewrites in several places, which keeps the code simple but can leave stale filesystem state behind.

## Test/Build Signals
- Build signal is straightforward: success requires available lockfile and checksum infrastructure plus C++ container support.
- Runtime signals include stable `cachedata` serialization, observable cache hits/misses through caller behavior, and bounded cache growth after `try_prune`.
- Corruption tends to surface as missed hits, missing files during prune, or inability to reload cache entries from `cachedata`.
