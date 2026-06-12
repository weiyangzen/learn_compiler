# Research: sources/cargo/crates/cargo-util/src/du.rs
## Purpose
- Provides a simple parallel disk-usage estimator for files under a directory, with optional gitignore-style include/exclude patterns.

## Important APIs/data structures
- `du(path, patterns)` is the public API and wraps errors with path context.
- `du_inner` sets up `OverrideBuilder`, `WalkBuilder`, a shared `AtomicU64` total, and a shared `Mutex<Option<anyhow::Error>>` for early termination on walk errors.

## Control flow
- Patterns are compiled into `ignore::overrides` relative to the input path.
- A parallel `ignore` walker traverses entries without honoring standard ignore files, hidden-file suppression, or parent/global gitignore behavior.
- Each visited entry attempts metadata lookup; regular files contribute `meta.len()` to the atomic counter, while any metadata or walk error stores one arbitrary error and requests `WalkState::Quit`.
- After the walk, the function returns the captured error if any, otherwise the relaxed-load byte total.

## Dependencies
- Uses `anyhow`, `ignore`, `portable_atomic::AtomicU64`, and synchronization primitives from `std::sync`.

## Integration points
- Useful for Cargo cache/reporting operations that need an approximate directory size without pulling in platform-specific disk accounting logic.
- Pattern semantics match `ignore` crate override syntax rather than shell globs.

## Risks
- The module explicitly undercounts true disk usage because it sums file byte lengths, not block usage, and ignores hard-link deduplication.
- Error capture is intentionally lossy in parallel mode; when multiple threads fail, only one arbitrary error is returned.
- Because the walker disables standard ignore behavior, callers must supply patterns intentionally if they expect filtering.

## Test/build signals
- No local tests in this file.
- Build confidence comes from the narrow API and mature external walker crates, but behavior around performance and approximation is documented rather than heavily verified here.
