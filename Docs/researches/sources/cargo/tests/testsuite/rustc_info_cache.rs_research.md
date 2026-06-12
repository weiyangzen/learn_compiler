# Research: sources/cargo/tests/testsuite/rustc_info_cache.rs

## Purpose
This file tests Cargo’s cache of rustc version/info probing. The goal is to prove that Cargo reuses cached compiler metadata when the compiler identity is unchanged, invalidates the cache when the compiler or wrapper changes, and honors the explicit cache-disable switch.

## Important APIs/data structures
- Constants `MISS`, `HIT`, and `UPDATE`: canonical log fragments used to classify cache state transitions.
- `project()`: builds both the main test package and helper compiler/wrapper binaries.
- `basic_manifest` / `basic_bin_manifest`: helper manifests for synthetic compiler and wrapper executables.
- `p.cargo("build").env("CARGO_LOG", "cargo::util::rustc=debug")`: exposes the internal debug logs that act as the primary assertions.
- `move_into_the_future()`: harness helper used on the fake compiler executable to simulate a modified timestamp.

## Control flow
- `rustc_info_cache` starts with a normal build and asserts a cache read failure, cache miss, and cache update on first use.
- It immediately reruns the same build to verify the steady-state path: Cargo reuses the existing cache and does not emit miss/update events.
- A third run sets `CARGO_CACHE_RUSTC_INFO=0` and confirms the cache layer is bypassed entirely.
- The test then compiles a helper binary that simply forwards to the real `rustc`; pointing `RUSTC` at this new path should create a distinct compiler identity and force a new cache entry.
- Repeating the build with the same alternate compiler proves the new cache entry is reusable.
- After touching the compiler executable into the future, the test expects another invalidation and cache rewrite, showing that Cargo keys on more than just the path.
- `rustc_info_cache_with_wrappers` repeats the same reasoning for both `RUSTC_WRAPPER` and `RUSTC_WORKSPACE_WRAPPER`, rebuilding the wrapper between runs to ensure wrapper changes participate in compiler identity.

## Dependencies
- `std::env` for platform executable suffix resolution.
- Internal prelude and project helpers.
- Cargo debug logging via `CARGO_LOG=cargo::util::rustc=debug`.

## Integration points
- Cargo’s rustc-probing layer and its on-disk cache.
- Environment-variable overrides for `RUSTC`, `RUSTC_WRAPPER`, and `RUSTC_WORKSPACE_WRAPPER`.
- Compiler identity hashing/invalidation based on executable path and modification state.
- Build error handling when the wrapper becomes a crashing program but the cached info remains reusable.

## Risks
- The suite depends on debug log wording, which is often less stable than user-facing diagnostics.
- Timestamp-based invalidation can be flaky on filesystems with coarse mtime resolution.
- Wrapper tests assume Cargo distinguishes wrapper changes from the underlying compiler path; cache key simplification would regress this.
- The failing-wrapper branch intentionally expects status `101` while still reporting a cache hit, so changes in failure timing could alter the observed path.

## Test/build signals
- The main signal is debug stderr content: “failed to read”, “cache miss”, “cache hit”, “updated”, and “different compiler”.
- First-run versus rerun behavior is distinguished by presence/absence of `MISS`, `HIT`, and `UPDATE`.
- Status codes confirm whether wrapper-induced compiler failures happen after cache lookup.
- Successful compilation of the helper compiler/wrapper binaries is a prerequisite signal that the invalidation scenarios are actually exercising alternate executables.
