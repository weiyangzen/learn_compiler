# Research: sources/gcc/gcc/config/dragonfly-rust.cc

## Purpose
Defines DragonFly BSD specific Rust target metadata for gccrs.

## Important APIs/Data Structures
- `dragonfly_rust_target_os_info()`: reports `target_family = "unix"`, `target_os = "dragonfly"`, `target_vendor = "unknown"`, and empty `target_env`.
- `TARGET_RUST_OS_INFO` override selects the function.
- `struct gcc_targetrustm targetrustm = TARGETRUSTM_INITIALIZER;`.

## Control Flow
- The file contributes a single Rust hook that pushes fixed metadata strings during target initialization.
- No branching or dynamic detection occurs.

## Dependencies
- Rust target hook headers `tm_rust.h`, `rust/rust-target.h`, and `rust/rust-target-def.h`.
- General GCC target selection determines when this file is linked.

## Integration Points
- Used by gccrs conditional compilation and target-info queries for DragonFly targets.
- Mirrors the role of `darwin-rust.cc` for a different OS family.

## Risks
- Metadata is intentionally simple; if Rust target triples for DragonFly gain more environment/vendor nuance, this hook would need extension.

## Test/Build Signals
- No local tests.
- Correct `cfg(target_os = "dragonfly")` style behavior is the main validation signal in Rust front-end builds.
