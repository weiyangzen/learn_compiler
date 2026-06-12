# Research: sources/gcc/gcc/config/i386/waitpkgintrin.h

## Purpose
This header exposes the WAITPKG instruction intrinsics for GCC's x86 GPR intrinsic family. It provides typed wrappers for address monitoring and low-power wait operations intended for fine-grained synchronization.

## Important APIs/Data Structures
The exported APIs are `_umonitor`, `_umwait`, and `_tpause`. `_umonitor` takes a pointer to monitor, while `_umwait` and `_tpause` take a control value plus a 64-bit deadline and return an `unsigned char` status. All three map directly to backend builtins.

## Control Flow
The file rejects direct inclusion outside `x86gprintrin.h`, then conditionally enables `target("waitpkg")`, defines the wrappers, and restores target options. There is no runtime branching inside the wrappers.

## Dependencies
Dependencies are the x86 GPR umbrella include path, the `waitpkg` target feature, and backend support for `__builtin_ia32_umonitor`, `__builtin_ia32_umwait`, and `__builtin_ia32_tpause`.

## Integration Points
`sources/gcc/gcc/config/i386/x86gprintrin.h` includes this file, so it integrates into GCC's broader general-purpose x86 intrinsic surface. These operations are typically consumed by runtimes or lock implementations that coordinate low-latency waiting.

## Risks
The wrappers are mechanically simple, but the exposed instructions have subtle memory-ordering and platform-availability constraints that are not represented in the API. Misuse will not be caught by the header itself.

## Test/Build Signals
The `x86gprintrin.h` include guard and `target("waitpkg")` pragma block are the main signals. Coverage should include compile tests for all three wrappers and execution tests on supported hardware to confirm status-return behavior.
