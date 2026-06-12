# Research: sources/gcc/gcc/config/fuchsia-rust.cc

## Purpose
This file supplies the Rust-front-end-specific OS metadata hook for Fuchsia targets. It is separate from the generic C/C++ Fuchsia target header and only initializes Rust target information.

## Important APIs/data structures
- `fushsia_rust_target_os_info` is the only local function.
- It populates Rust target metadata through repeated `rust_add_target_info` calls.
- `TARGET_RUST_OS_INFO` is rebound to that function.
- `struct gcc_targetrustm targetrustm = TARGETRUSTM_INITIALIZER` publishes the Rust target hook table.

## Control flow
- During Rust target initialization, GCC Rust calls `TARGET_RUST_OS_INFO`.
- That dispatches to `fushsia_rust_target_os_info`, which adds four key-value pairs:
  - `target_family = "unix"`
  - `target_os = "fushsia"`
  - `target_vendor = "unknown"`
  - `target_env = ""`
- No other control flow exists; the file is a one-hook installer.

## Dependencies
- Depends on Rust front-end interfaces from `rust/rust-target.h` and `rust/rust-target-def.h`.
- Requires target manager declarations from `tm_rust.h`.
- Assumes Fuchsia target configuration already selected the correct target backend.

## Integration points
- Integrated only when building the GCC Rust front end for Fuchsia targets.
- Complements, rather than replaces, the generic Fuchsia target macros in `fuchsia.h`.

## Risks
- The function and OS string are spelled `fushsia`, not `fuchsia`; if this spelling is not mirrored intentionally by the Rust front end, it is a likely source of incorrect Rust target metadata.
- Because the file is tiny and hook-based, regressions would not show until Rust target introspection or conditional compilation depends on these exact strings.

## Test/build signals
- A clean GCC Rust build confirms the hook table compiles.
- Functional validation would require Rust target-info or conditional-compilation tests checking `target_os`, `target_family`, and related cfg values for Fuchsia.
