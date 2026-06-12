# Research: sources/cargo/src/cargo/util/rustc.rs

## Purpose
This module discovers `rustc` metadata and caches command outputs keyed by a compiler/environment fingerprint so Cargo can avoid repeatedly paying the cost of invoking `rustc -vV` and similar probes.

## Important APIs/Data Structures
- `Rustc` stores `path`, optional wrappers, `verbose_version`, parsed `version`, `host`, `commit_hash`, and a mutex-protected `Cache`.
- `Cache { cache_location, dirty, data }` holds persisted command-output state.
- `CacheData` stores a `rustc_fingerprint` plus `outputs` and `successes` maps.
- `Output` stores success status, exit metadata, stdout, and stderr for one cached process invocation.

## Control Flow
- `Rustc::new` loads or initializes the cache, runs `rustc -vV` through `cached_output`, and parses `host`, `release`, and `commit-hash` lines from the output.
- `process`, `workspace_process`, and `process_no_wrapper` construct `ProcessBuilder`s with the correct wrapper layering and argfile retry support.
- `cached_output` fingerprints a command plus extra caller-supplied fingerprint data, returns cached results on hits, or executes and records UTF-8 stdout/stderr on misses.
- `Cache::load` compares the persisted `rustc_fingerprint` to the current environment; mismatches or read failures invalidate the cache.
- `Drop for Cache` writes JSON back to disk only if `dirty`.
- `rustc_fingerprint` mixes executable identity, wrapper identity, file metadata, and rustup environment/toolchain details into a stable hash.

## Dependencies
- Uses `ProcessBuilder`, `ProcessError`, `filetime`, `serde_json`, `InternedString`, `StableHasher`, and `apply_env_config`.

## Integration Points
- Re-exported from `util/mod.rs`.
- Core build planning and compiler invocation paths depend on this type for rustc metadata and cached probe outputs.
- Fingerprint stability is tightly coupled to `hex.rs` / `hasher.rs` stable hashing choices.

## Risks
- Cache correctness depends on the fingerprint including every relevant environmental influence; missed inputs can cause stale probe reuse.
- Non-UTF8 process output is treated as an error.
- Rustup-managed toolchains receive special handling and can disable caching if Cargo cannot prove the effective compiler identity.

## Test/Build Signals
This file has no local tests. Its main signal is extensive runtime use plus explicit debug/warn logging around cache reuse, invalidation, and persistence.
