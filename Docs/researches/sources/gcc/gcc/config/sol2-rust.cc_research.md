# Research: sources/gcc/gcc/config/sol2-rust.cc

## Purpose
This file provides Solaris target metadata for the GCC Rust front end.

## Important APIs/Data Structures
- Hook implementation `solaris_rust_target_os_info`.
- Rust target registration API `rust_add_target_info`.
- Hook binding via `TARGET_RUST_OS_INFO` and `targetrustm`.

## Control Flow
When the Rust front end requests OS metadata, `solaris_rust_target_os_info` publishes the Solaris target tuple fragments: `target_family=unix`, `target_os=solaris`, `target_vendor=sun`, and an empty `target_env`.

## Dependencies
It depends on Rust target headers `tm_rust.h`, `rust/rust-target.h`, and `rust/rust-target-def.h`, along with generic GCC target headers.

## Integration Points
This is the Rust-language counterpart to the D and C++ Solaris support files. It feeds target configuration data into Rust conditional compilation and target-introspection logic without affecting code generation specs directly.

## Risks
The implementation is simple, but the reported vendor/environment strings are ABI-facing metadata. If the Rust front end or Solaris target triple conventions change, these hard-coded values could diverge from the rest of the toolchain.

## Test/Build Signals
Signals come from Rust target-info tests on Solaris and from successful initialization of the Rust target hook table during build. Users would notice regressions through wrong `cfg` values rather than compiler crashes.
