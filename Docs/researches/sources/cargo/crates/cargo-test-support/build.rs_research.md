# Research: sources/cargo/crates/cargo-test-support/build.rs

## Purpose
Supplies compile-time configuration and environment values needed by the test-support crate, especially for cross-compilation helpers and cfg checking.

## Important APIs/Data Structures
- Emits `cargo:rustc-check-cfg=cfg(emulate_second_only_system)` to register a custom cfg name for linting.
- Emits `cargo:rustc-env=NATIVE_ARCH=<TARGET>` so the library can embed the compilation target triple.
- Emits `cargo:rerun-if-changed=build.rs` to keep rebuild triggers minimal.

## Control Flow
- Cargo executes `main` before compiling the crate.
- The script reads the `TARGET` environment variable and forwards it as `NATIVE_ARCH`.
- Rustc receives the declared cfg allowance and env var during crate compilation.

## Dependencies
- Standard library only

## Integration Points
- [src/cross_compile.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/cross_compile.rs) reads `env!("NATIVE_ARCH")`.
- [src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/lib.rs) checks `cfg!(emulate_second_only_system)` in `is_coarse_mtime`.

## Risks
- Assumes Cargo always provides `TARGET`; missing environment would panic.
- The custom cfg registration must stay synchronized with code using `cfg!(emulate_second_only_system)` to avoid unexpected-cfg lint noise.

## Test/Build Signals
- Build-script output is a prerequisite for the cross-compile and coarse-mtime helpers to behave correctly.
- The narrow rerun rule indicates stable build behavior unless the script itself changes.
