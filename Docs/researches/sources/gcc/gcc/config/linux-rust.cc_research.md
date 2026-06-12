# Research: sources/gcc/gcc/config/linux-rust.cc

## Purpose
This file provides Linux-family target metadata for the GCC Rust front end. It maps Linux, Android, and libc-flavor choices onto Rust target key/value pairs.

## Important APIs/Data Structures
The single substantive function is `linux_rust_target_os_info`, exported through `TARGET_RUST_OS_INFO`. It emits Rust target info pairs such as `target_family`, `target_vendor`, `target_os`, and `target_env` using `rust_add_target_info`.

## Control Flow
When the Rust front end initializes target metadata, this hook adds `unix` family and `unknown` vendor, chooses `android` or `linux` for `target_os`, then selects `gnu`, `musl`, `uclibc`, or the empty string for `target_env` depending on Linux libc options.

## Dependencies
It depends on GCC target option macros from the Linux configuration layer, on `tm_rust.h`, and on Rust front-end helpers from `rust/rust-target.h` and `rust/rust-target-def.h`. A local fallback defines `TARGET_ANDROID` as `0` if the option is unavailable.

## Integration Points
The exported `targetrustm` instance is the integration point with the Rust front end. This file ensures the backend’s libc and Android choices are reflected in Rust conditional compilation and target metadata queries.

## Risks
The logic is compact, but semantic drift is possible if Linux libc selection changes elsewhere without updating the Rust mapping. The empty-string fallback for unknown envs also means unsupported combinations could degrade silently rather than failing loudly.

## Test/Build Signals
Signals include Rust target-info tests confirming `target_os` and `target_env` values for Linux, Android, glibc, musl, and uClibc configurations. Build failures would usually come from Rust hook API changes or missing target macros.
