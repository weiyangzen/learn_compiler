# Research: sources/cargo/benches/benchsuite/src/bin/capture-last-use.rs

## Purpose
This binary captures a realistic sample of Cargo's global cache last-use database from a developer machine and serializes both the database and a randomized update workload for benchmarking.

## Important APIs/Data Structures
- Uses `GlobalContext`, `GlobalCacheTracker`, and `DeferredGlobalLastUse`.
- Writes `global-cache-sample` as the captured database and `random-sample` as CSV-like lines of registry/package/size.
- Traverses cache structures represented by `RegistryCrate`, `RegistrySrc`, and `GitCheckout`.
- Uses a `HashMap` to count source entries by registry and `rand::prelude::*` sampling to choose 500 random records from the largest registry.

## Control Flow
- Creates a local Cargo home rooted under the benchmark directory and configures a global context for the `gc` command path.
- Acquires the package cache lock and initializes an empty tracker database.
- Walks the real `CARGO_HOME` registry cache, registry source directories, and git checkouts, recording modified timestamps and sizes into deferred updates.
- Saves the tracker DB, renames it into the checked-in sample path, removes the lockfile, then derives and writes the random sample file.

## Dependencies
- Depends on the current machine having a populated Cargo home with `registry/cache`, `registry/src`, and `git/checkouts`.
- Uses `cargo_util::du` to compute directory sizes.
- Consumes random sampling from `rand` and filesystem metadata from the standard library.

## Integration Points
- Produces the fixture files consumed by `benches/global_cache_tracker.rs`.
- Encodes assumptions about Cargo home layout and global cache tracker schema.

## Risks
- It is intentionally environment-sensitive and will panic on missing directories, malformed states, or empty samples.
- The random sample is nondeterministic because it uses `rand::rng()` without a fixed seed; regenerated benchmark data may vary between runs.
- Running it on atypical Cargo homes can create unrepresentative benchmark fixtures that later skew performance analysis.

## Test/Build Signals
- Not exercised by normal CI beyond compilation as part of the benchsuite package.
- A successful run proves the local cache layout still matches the traversal logic and current tracker schema.
