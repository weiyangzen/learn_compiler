# Research: sources/cargo/crates/build-rs-test-lib/Cargo.toml

## Purpose
This manifest defines a tiny internal test crate used to smoke-test the `build-rs` helper library from an actual `build.rs` invocation context.

## Important APIs/Data Structures
- Package is unpublished and intentionally does not inherit workspace lints.
- Feature `unstable` forwards directly to `build-rs/unstable`.
- `build-rs` is the sole build dependency.

## Control Flow
- Building this crate runs its `build.rs`, which exercises `build-rs` input and output APIs.
- The regular crate code then asserts that a cfg emitted by the build script is visible during compilation.

## Dependencies
- Depends only on the local `build-rs` crate for build-time behavior.
- Shares edition settings with the workspace.

## Integration Points
- Provides end-to-end verification for `build-rs` without coupling to Cargo's main crate.
- Feature forwarding lets the test crate exercise unstable `build-rs` APIs conditionally.

## Risks
- Opting out of inherited lints is deliberate for a compact test, but it also means policy drift here may be less visible.
- Because the crate is tiny, it validates API presence more than nuanced semantics.

## Test/Build Signals
- Successful compilation is the main signal: the build script must run and set the expected cfg.
- Feature-gated builds can additionally exercise unstable input readers.
