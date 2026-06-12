# Research: sources/cargo/tests/testsuite/utils/tools.rs

## Purpose
This utility file provides reusable helper executables for tests that need stand-in external tools. Instead of assuming host tools exist or writing one-off binaries inline in each test, it lazily builds and caches small Rust programs such as a rustc wrapper, a basic echo tool, a cargo subcommand, and a clippy-driver wrapper.

## Important APIs/Data Structures
- Global caches:
  - `ECHO_WRAPPER: OnceLock<Mutex<Option<PathBuf>>>`
  - `ECHO: OnceLock<Mutex<Option<PathBuf>>>`
  - `CLIPPY_DRIVER: OnceLock<Mutex<Option<PathBuf>>>`
- Public helpers:
  - `echo_wrapper() -> PathBuf`
  - `echo() -> PathBuf`
  - `echo_subcommand() -> Project`
  - `wrapped_clippy_driver() -> PathBuf`
- Fixture APIs:
  - `project()`, `.at(...)`, `.file(...)`, `.build()`, `.cargo("build")`, `.bin(...)`
- Support imports:
  - `paths::global_root()` for stable tool build locations,
  - `basic_manifest(...)`,
  - `cargo_util::paths::resolve_executable(...)` for trying the system `echo`.

## Control Flow
Each helper is lazy and cache-backed:
1. Lock or initialize a global cache slot.
2. If a path is already cached, return it immediately.
3. Otherwise build or resolve the helper executable.
4. Cache the resulting path and return it.

Per-helper behavior:
- `echo_wrapper()` builds a binary that:
  - expands `@argfile` arguments,
  - prints `WRAPPER CALLED: ...` to stderr,
  - then execs the real rustc command passed as its first argument.
- `echo()` first tries to resolve a host `echo` executable; if unavailable, it builds a fallback binary that prints joined arguments.
- `echo_subcommand()` builds a `cargo-echo` binary implementing a trivial Cargo subcommand that prints its arguments.
- `wrapped_clippy_driver()` builds a binary that accepts the rustc path as argv[1], forwards remaining args to rustc, and exits with the child status.

## Dependencies
- `crate::prelude::*`
- `cargo_test_support::{Project, basic_manifest, paths, project}`
- `std::path::{Path, PathBuf}`
- `std::sync::{Mutex, OnceLock}`
- `cargo_util::paths::resolve_executable`

## Integration Points
- Supports tests that verify Cargo integration with:
  - `RUSTC_WRAPPER`,
  - arbitrary external commands,
  - Cargo subcommand discovery (`cargo-echo`),
  - clippy-driver-like wrappers.
- Writes helper crates under the test infrastructure's global root so multiple tests can reuse compiled artifacts.
- Returns plain filesystem paths, making these tools easy to inject into env vars or config files.

## Risks
- Global caching improves speed but assumes the built helper binaries remain valid for the lifetime of the process.
- The helper crates are intentionally minimal; they model command-shape behavior, not full fidelity of the real tools they mimic.
- The fallback `echo()` path differs by platform because Unix may use a host executable while Windows commonly builds the Rust fallback.

## Test/Build Signals
- Positive signal is successful compilation of the helper binaries and stable returned paths across repeated calls.
- `echo_wrapper()` is especially useful as a build-signal tool because it surfaces the exact command line Cargo generated for rustc.
- The file improves determinism of higher-level tests by replacing host-specific external-tool assumptions with controlled fixtures.
