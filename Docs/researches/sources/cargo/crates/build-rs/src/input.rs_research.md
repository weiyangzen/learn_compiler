# Research: sources/cargo/crates/build-rs/src/input.rs

## Purpose
This module provides the typed "input" half of the `build-rs` crate. It reads Cargo-populated build-script environment variables, converts them into Rust types, and automatically emits `rerun-if-env-changed` directives for the variables it observes.

## Important APIs/Data Structures
- Trait `Env` abstracts environment access with `get` and `is_present`.
- `ProcessEnv` implements `Env` via `std::env::var_os`.
- `RerunIfEnvChanged<E>` wraps another `Env` and automatically calls `output::rerun_if_env_changed` whenever a key is read.
- `ENV` is a global `RerunIfEnvChanged<ProcessEnv>` instance used by public accessors.
- Public accessor families cover executable paths (`cargo`, `rustc`, `rustdoc`), target/build metadata (`target`, `host`, `num_jobs`, `opt_level`, `debug`, `profile`), Cargo cfg values, package metadata, encoded rustflags, and dependency metadata.

## Control Flow
- Public accessor functions read one or more environment variables through `ENV`, causing implicit `cargo::rerun-if-env-changed` emission.
- Name-sensitive accessors validate keys with helpers from `ident.rs` before constructing environment-variable names.
- Conversion helpers translate `OsString` into `PathBuf`, `String`, parsed numeric types, optional values, or split string lists.
- Missing required variables trigger `var_or_panic`, while optional or empty-string values become `Option` or empty collections depending on the API.
- A nested `cfg` module groups typed readers for compiler cfgs, with some functions gated behind the crate's `unstable` feature.

## Dependencies
- Depends on `ident.rs` for validation and `output.rs` for rerun directives.
- Uses only standard-library environment and path facilities beyond that.
- Unstable APIs are conditionally compiled and documented according to crate feature flags.

## Integration Points
- Intended for direct use from consumer `build.rs` files, as shown by `build-rs-test-lib/build.rs`.
- Couples read access with rebuild sensitivity, reducing a common class of stale-build mistakes for build scripts.

## Risks
- Automatic `rerun-if-env-changed` is helpful but may surprise callers who expected pure reads with no emitted output side effects.
- Many accessors panic on missing data or invalid Unicode, which is acceptable for build scripts but unforgiving for libraries wrapping untrusted environments.
- Empty-string handling is API-specific; callers must understand when `""` becomes `None` versus an empty `Vec`.

## Test/Build Signals
- Smoke-tested end to end by the `build-rs-test-lib` build script.
- Compiler errors or build-script panics surface quickly if Cargo changes environment-variable contracts.
