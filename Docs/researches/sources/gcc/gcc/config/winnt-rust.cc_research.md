# Research: sources/gcc/gcc/config/winnt-rust.cc

## Purpose
This source provides Windows target metadata for the GCC Rust front end. It classifies the environment as Windows family, Windows OS, PC vendor, and GNU environment.

## Important APIs/data structures
- `winnt_rust_target_os_info()`: registers Rust target metadata.
- `rust_add_target_info(...)`: Rust front-end metadata API.
- `struct gcc_targetrustm targetrustm = TARGETRUSTM_INITIALIZER`: Rust target hook table instance.

## Control flow
When the hook runs, it unconditionally records four strings: `windows`, `windows`, `pc`, and `gnu` for the respective target keys. The file binds that function to `TARGET_RUST_OS_INFO`.

## Dependencies
It depends on GCC Rust headers `tm_rust.h`, `rust/rust-target.h`, and `rust/rust-target-def.h`, plus generic target configuration headers.

## Integration points
This hook feeds Rust conditional compilation and target identification for Windows GNU targets. It is the Windows analogue of `vxworks-rust.cc`.

## Risks
As with the VxWorks Rust hook, the risk is mostly semantic drift if Rust expects richer target metadata later. Incorrect values would affect `cfg`-based code selection rather than backend correctness directly.

## Test/build signals
Rust front-end tests inspecting target metadata or `cfg(windows)` behavior are the best signal. Successful compilation against the current Rust target hook interfaces is the basic build signal.
