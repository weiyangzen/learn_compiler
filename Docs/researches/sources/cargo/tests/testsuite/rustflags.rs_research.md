# Research: sources/cargo/tests/testsuite/rustflags.rs

## Purpose
This file is the main regression suite for Cargo’s rustflags behavior. It covers env/config sourcing, host-vs-target application rules, build-script behavior, target-specific and cfg-specific overrides, fingerprinting/rebuild effects, `--remap-path-prefix` normalization, misspelled env warnings, and unstable host-config interactions.

## Important APIs/data structures
- `project()` and `project_in_home()`: create package trees, including cases that rely on home-directory config discovery.
- `registry::Package`: publishes external dependencies for remap-path-prefix and shared dependency scenarios.
- `RawOutput`: captured command result used by local helpers to parse rustc invocation flags.
- `get_c_metadata(output)` / `get_c_extra_filename(output)`: local regex-driven helpers that extract `-C metadata=` and `-C extra-filename=` from rustc command lines for comparison across builds.
- `rustc_host()`, `paths`, and config fragments like `[build]`, `[target.<triple>]`, `[target.'cfg(...)']`, `[host]`, and `target-applies-to-host`.
- `assert_data_eq!`: used for invariant comparisons where the build should be identical despite path remapping differences.

## Control flow
- The first large block compares `RUSTFLAGS` behavior with and without `--target`, across libs, bins, examples, tests, benches, build scripts, and build-script dependencies.
- A parallel second block repeats the same matrix for `build.rustflags` config, establishing that environment and config share most semantics.
- Recompile tests show that changing rustflags invalidates fingerprints, while repeating the same effective flags preserves freshness.
- Home-config coverage checks Cargo’s config discovery path when the project itself lives under the home directory.
- Another cluster moves from global `[build]` flags to target-specific flags under `[target.<host>]` and `[target.'cfg(...)']`, including precedence over `[build]`.
- Several tests exercise the unstable `target-applies-to-host` model, showing legacy behavior, the effect of explicitly setting it to false, and the interaction with `[host]` config for shared build dependencies.
- Later tests validate tolerant parsing of string vs array forms for rustflags, successful handling of multiple matching cfg tables, and warnings for misspelled `RUST_FLAGS`.
- The remap-path-prefix block ensures path-remapping changes do not perturb Cargo’s metadata or extra-filename hashing, even though the raw flag values differ.

## Dependencies
- `std::fs` for writing config files mid-test and home config setup.
- Internal prelude plus `cargo_test_support` helpers for manifests, paths, and host-triple discovery.
- `snapbox::assert_data_eq` and `regex` in local helper functions.
- Nightly masquerading for `target-applies-to-host` and `host-config` coverage.

## Integration points
- Cargo config/env loading and precedence for rustflags.
- Unit graph classification between target artifacts and host artifacts such as build scripts and build-dependencies.
- Fingerprinting/incremental rebuild logic when rustflags change.
- Rustc command-line construction and hashing normalization for `--remap-path-prefix`.
- Unstable host/target configuration model, especially `[host]` vs `[build]` behavior for shared dependencies.

## Risks
- This file encodes a large matrix of legacy and unstable behavior; small changes in target/host classification can cascade into many failures.
- The distinction between “flags used to probe rustc target info” and “flags used for actual compilation” is subtle and appears in many error snapshots.
- Mid-test config rewriting and home-directory discovery can be environment-sensitive.
- The regex-based metadata extraction assumes stable rustc command formatting around `-C metadata` and `-C extra-filename`.
- The unstable `target-applies-to-host` semantics are evolving; these tests intentionally freeze current behavior, including legacy exceptions.

## Test/build signals
- Most scenarios use explicit Cargo failures caused by bogus rustflags, making flag propagation visible via early rustc target-info errors.
- Freshness/rebuild behavior is signaled by whether a repeated command yields plain `[FINISHED]` or triggers a new compile.
- Verbose rustc command snapshots confirm which cfg flags reached which compilation units.
- The remap-path-prefix tests compare extracted metadata/extra-filename strings across clean builds to ensure hashing invariants hold.
- Doctest/documentation-adjacent behavior is also sampled through `target_applies_to_host_rustdocflags_works`, showing that doc compilation honors the same host/target model.
