# Research: sources/ccache/unittest/test_inodecache.cpp

## Purpose
This file validates the optional inode cache used to memoize file-content digests and temporal-macro scan results by filesystem identity.

## Important APIs/data structures
- `InodeCache::available`, constructor, `get`, `put`, `drop`, `get_path`, and hit/miss/error counters.
- `InodeCache::ContentType::{raw, checked_for_temporal_macros}`.
- `Hash::Digest` and `HashSourceCodeResult`.
- Local helpers `inode_cache_available`, `init`, and `put`.

## Control flow
The suite is skipped entirely when the current filesystem cannot support inode caching. It then checks disabled-mode behavior, lookup misses for unseen files, successful put/get cycles with file-content changes invalidating cached entries, explicit cache-file deletion via `drop()`, and separation of cached entries by content type so raw and pre-scanned variants do not collide.

## Dependencies
The file depends on `ccache/config.hpp`, `ccache/context.hpp`, `ccache/hash.hpp`, `ccache/inodecache.hpp`, several filesystem/file-descriptor utilities, doctest, POSIX file APIs, chrono literals, and `testutil.hpp`.

## Integration points
The inode cache sits between filesystem metadata and expensive source hashing. The tests show it stores both digest bytes and temporal-macro classification, so it integrates directly with source hashing and direct-mode safety checks.

## Risks
Behavior is platform and filesystem dependent; that is why the whole suite is availability-gated. It does not cover concurrent access, corruption recovery, or eviction/aging beyond immediate lookup invalidation.

## Test/build signals
The `InodeCache` suite is a strong environment-dependent signal that inode-based memoization is safe to enable and behaves correctly on the current filesystem.
