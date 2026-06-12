# Research: sources/gcc/gcc/config/i386/i386-rust.h

## Purpose
This header wires the x86 Rust CPU-info implementation into the target hook interface by declaring the implementation function and defining the target-hook macro.

## Important APIs/data structures
- `extern void ix86_rust_target_cpu_info (void);`: declaration for the implementation in `i386-rust.cc`.
- `#define TARGET_RUST_CPU_INFO ix86_rust_target_cpu_info`: target hook binding used by the x86 target configuration.

## Control flow
- The header itself has no runtime control flow.
- Its effect is configurational:
  any target hook table or target macro expansion that references `TARGET_RUST_CPU_INFO` will resolve to `ix86_rust_target_cpu_info()`.

## Dependencies
- Depends on the Rust frontend target-hook mechanism expecting a `TARGET_RUST_CPU_INFO` macro with this callable signature.
- Coupled directly to `i386-rust.cc`, which must provide the declared function.

## Integration points
- Serves as the narrow glue layer between the generic Rust target hook machinery and the x86-specific implementation.
- Likely included from x86 target configuration headers so the Rust frontend sees the hook without knowing about `i386-rust.cc` directly.

## Risks
- Minimal surface, but a signature mismatch between declaration and implementation would break the build.
- If the hook macro name changes in frontend infrastructure, this file would become stale silently until integration is rebuilt.

## Test/build signals
- Compile/link success is the main signal.
- Any Rust frontend integration test that expects x86 target CPU info indirectly validates that this macro binding is active.
