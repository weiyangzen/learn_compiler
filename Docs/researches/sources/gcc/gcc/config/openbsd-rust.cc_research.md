# Research: sources/gcc/gcc/config/openbsd-rust.cc

## Purpose
This file provides the Rust front-end target OS metadata for OpenBSD so target-specific `cfg`-style information can be surfaced consistently.

## Important APIs/data structures
- `openbsd_rust_target_os_info()` registers four key/value pairs through `rust_add_target_info`:
  - `target_family = "unix"`
  - `target_os = "openbsd"`
  - `target_vendor = "unknown"`
  - `target_env = ""`
- `targetrustm` is created from `TARGETRUSTM_INITIALIZER` after overriding `TARGET_RUST_OS_INFO`.

## Control flow
When the Rust front end initializes target metadata for an OpenBSD target, GCC dispatches through `TARGET_RUST_OS_INFO` to `openbsd_rust_target_os_info()`, which registers static OS-identification strings for later frontend queries.

## Dependencies
- GCC configuration headers: `config.h`, `system.h`, `coretypes.h`, `tm.h`, `tm_rust.h`.
- Rust front-end target interfaces: `rust/rust-target.h` and `rust/rust-target-def.h`.

## Integration points
- Integrates with the Rust target hook table through `TARGET_RUST_OS_INFO` and `struct gcc_targetrustm`.
- Complements generic OpenBSD target configuration by exposing frontend-specific metadata rather than linker or preprocessor policy.

## Risks
- Values are hard-coded and minimal. If Rust frontend expectations for vendor/environment strings change, this file would need to track that.
- The empty `target_env` is deliberate but could confuse code that assumes a named environment is always present.

## Test/build signals
- Build signal is successful integration with the Rust frontend target hook structure.
- Behavioral signal would come from Rust frontend tests that inspect target metadata for OpenBSD.
