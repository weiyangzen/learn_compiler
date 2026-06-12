# Research: sources/gcc/gcc/config/netbsd-rust.cc

## Purpose
This file provides NetBSD OS metadata to GCC’s Rust front end by implementing the `TARGET_RUST_OS_INFO` hook.

## Important APIs/data structures
- `netbsd_rust_target_os_info()`: publishes `target_family=unix`, `target_os=netbsd`, `target_vendor=unknown`, and an empty `target_env`.
- `gcc_targetrustm targetrustm = TARGETRUSTM_INITIALIZER`: exports the Rust target hook table.

## Control flow
The file installs a single target hook via `#define TARGET_RUST_OS_INFO netbsd_rust_target_os_info`. When the Rust front end queries OS metadata, GCC dispatches through this hook.

## Dependencies
- GCC target headers: `tm.h`, `tm_rust.h`.
- Rust front-end target support: `rust/rust-target.h`, `rust/rust-target-def.h`.

## Integration points
- Affects Rust conditional compilation and target metadata exposure for NetBSD targets.
- Sits alongside similar per-language NetBSD hook files such as `netbsd-d.cc`.

## Risks
- Hard-coded metadata must remain aligned with Rust front-end expectations.
- The empty `target_env` is intentional but easy to mishandle if future Rust target logic distinguishes environment strings more strictly.

## Test/build signals
- Builds only with the Rust front end enabled.
- Good tests are Rust cfg checks for `target_os = "netbsd"` and `target_family = "unix"`.

