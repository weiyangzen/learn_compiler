# Research: sources/cargo/src/cargo/util/mod.rs

## Purpose
This is the top-level utility module hub for Cargo. It re-exports the utility surface area, declares the submodules, and provides a handful of general-purpose helpers used across the codebase.

## Important APIs/Data Structures
- Re-exports major utility types such as `CargoResult`, `Filesystem`, `Graph`, `IntoUrl`, `BuildLogger`, `Progress`, `Queue`, `Rustc`, and `OptVersionReq`.
- Declares utility submodules including `errors`, `flock`, `frontmatter`, `network`, `rustc`, `sqlite`, and more.
- Defines helper functions `is_rustup`, `elapsed`, `indented_lines`, `truncate_with_ellipsis`, `try_canonicalize`, and `get_umask`.
- Defines `HumanBytes(u64)` for user-facing byte formatting.

## Control Flow
- Most of the file is static module wiring and public re-exports.
- Helper functions are straightforward adapters: `elapsed` formats durations, `HumanBytes` formats IEC units, `truncate_with_ellipsis` bounds display width naively by character count, and `try_canonicalize` adds a Windows fallback to absolute-path conversion.
- `get_umask` caches the process umask with `OnceLock` to avoid repeated unsafe calls.

## Dependencies
- Pulls together many local utility modules and re-exports `cargo_util_terminal::style` plus `futures::executor::{block_on, block_on_stream}` for internal use.

## Integration Points
- This file is the import gateway for much of Cargo's utility layer.
- `local_poll_adapter.rs` depends on the private `block_on_stream` re-export defined here.
- Many other modules referenced in the requested file set are re-exported here for convenient use elsewhere.

## Risks
- Re-export decisions here define a large portion of Cargo's internal API surface.
- Some helpers, like `truncate_with_ellipsis`, intentionally trade correctness for low dependency overhead.
- Platform-specific helpers (`try_canonicalize`, `get_umask`) encode behavior differences in one central place.

## Test/Build Signals
This file includes tests for `HumanBytes`. Most other assurance comes from the fact that nearly all utility-module imports flow through this module.
