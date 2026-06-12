# Research: sources/gcc/gcc/rust/checks/errors/borrowck/ffi-polonius/Cargo.toml

## Purpose
- Defines the Rust crate that bridges GCC Rust borrow-check facts into the `polonius-engine`.
- Configures the crate as a `staticlib`, which matches the C++-driven FFI integration used by `rust-polonius.cc` and `rust-polonius.h`.

## Important APIs/Data Structures
- Package metadata identifies the crate as `ffi-polonius`, version `0.1.0`, edition `2018`, under `GPL-3`.
- `[lib] crate-type = ["staticlib"]` is the key integration setting because GCC links a native archive, not a Rust dylib.
- `[dependencies]` declares `polonius-engine = "0.13.0"`.
- `[patch.crates-io]` redirects `log`, `datafrog`, `polonius-engine`, and `rustc-hash` to vendored local paths.

## Control Flow
- Cargo reads this manifest before compilation, resolves dependencies, applies the local patches, and builds the crate into a static library.
- The manifest does not define runtime behavior, but it controls which Polonius implementation the Rust FFI code actually executes.

## Dependencies
- Hard dependency on `polonius-engine`.
- Softly depends on a local vendored layout under `vendor/` because `[patch.crates-io]` rewrites crate resolution away from the public registry.

## Integration Points
- `src/lib.rs` assumes the `polonius-engine` API exposed by version `0.13.0`.
- The C++ wrappers call into exported `extern "C"` functions from the resulting static library, so the crate type here is essential.
- Vendoring aligns the Rust build with GCC's preference for controlled third-party source snapshots.

## Risks
- `edition = "2018"` may become friction if upstream Polonius or toolchain assumptions shift, though the current code appears simple enough to remain compatible.
- Local path patches make the build sensitive to repository layout; missing or stale `vendor/` contents will fail builds.
- Any upstream Polonius API change requires coordinated edits here and in `src/lib.rs`.

## Test/Build Signals
- Build success depends on Cargo finding all vendored patch paths and producing a native static archive.
- The tiny manifest surface suggests this crate is intentionally constrained, which reduces integration variance.
- No test target configuration appears here; validation is likely through compiler integration or standalone Cargo builds.
