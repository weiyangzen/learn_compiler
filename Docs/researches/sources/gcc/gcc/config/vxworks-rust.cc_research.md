# Research: sources/gcc/gcc/config/vxworks-rust.cc

## Purpose
This file supplies the Rust front end’s VxWorks target metadata. It teaches GCC Rust how to expose VxWorks as a Unix-family GNU environment with Wind River vendor branding.

## Important APIs/data structures
- `vxworks_rust_target_os_info()`: populates Rust target key/value metadata.
- `rust_add_target_info(...)`: Rust front-end API used to register `target_family`, `target_os`, `target_vendor`, and `target_env`.
- `struct gcc_targetrustm targetrustm = TARGETRUSTM_INITIALIZER`: installs the target hook table instance.

## Control flow
At hook invocation time, the helper unconditionally adds four target descriptors: `unix`, `vxworks`, `wrs`, and `gnu`. The file then binds that function to `TARGET_RUST_OS_INFO`.

## Dependencies
It depends on `tm_rust.h`, `rust/rust-target.h`, and `rust/rust-target-def.h`, plus generic GCC target headers. There is no dependency on the C/C++ target hook tables.

## Integration points
The Rust front end reads this hook while computing conditional compilation information and target triples. It parallels `winnt-rust.cc`, but for VxWorks-specific values.

## Risks
The mapping is intentionally simple and may become incomplete if Rust-side target metadata expands. Any mismatch with expected `cfg(...)` keys in the Rust ecosystem would surface as compatibility issues rather than compiler crashes.

## Test/build signals
The strongest signal is a Rust front-end test that inspects emitted target info or `cfg` behavior for a VxWorks target. Build success also confirms the targetrust hook table remains ABI-compatible with the current Rust front-end interfaces.
