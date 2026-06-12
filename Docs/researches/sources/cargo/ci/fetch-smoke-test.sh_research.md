# Research: sources/cargo/ci/fetch-smoke-test.sh

## Purpose
This script performs a lightweight end-to-end fetch test for the built Cargo binary, with emphasis on the static-curl and vendored-OpenSSL configuration used in CI.

## Important APIs/Data Structures
- Uses `set -ex` to echo commands and fail on error.
- Reads `RUNNER_TEMP` and checks for a root `Cargo.toml`.
- Computes a feature string on non-Windows hosts: `vendored-openssl,curl-sys/static-curl,curl-sys/force-system-lib-on-osx`.
- Overrides `CARGO_HOME` to a fresh temporary directory.

## Control Flow
- Verifies required environment and working directory assumptions.
- On non-Windows hosts, enables vendored OpenSSL and static curl features and exports `LIBZ_SYS_STATIC=1`.
- Builds Cargo with the feature set.
- Uses the freshly built `target/debug/cargo` binary to run `cargo fetch` with a clean temporary Cargo home.
- Removes the temporary home afterward.

## Dependencies
- Depends on the main Cargo workspace and a working Rust toolchain.
- Depends on runner networking because `cargo fetch` must contact registries.
- Uses platform detection through `rustc -Vv | grep host:`.

## Integration Points
- Called near the end of the `test` job in the main CI workflow after intermediate cleanup.
- Exercises the root manifest's transport and vendoring features from a realistic binary invocation path.

## Risks
- Network flakiness can cause false negatives unrelated to code changes.
- The `FEATURES` variable is empty on Windows; behavior then relies on Cargo's defaults, making platform coverage asymmetric.
- Assumes `target/debug/cargo` exists from the preceding build and test steps.

## Test/Build Signals
- Passing output proves Cargo can be built with the intended transport stack and perform a real fetch with a clean home directory.
- Command echoing from `set -x` provides a detailed CI trace on failure.
