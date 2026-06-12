# Research: sources/gcc/gcc/config/i386/xsaveintrin.h

## Purpose
This header defines GCC's base XSAVE/XRSTOR intrinsic wrappers, including the XCR accessors used to manage extended processor state.

## Important APIs/Data Structures
- Public wrappers are `_xsave`, `_xrstor`, `_xsetbv`, `_xgetbv`, and on x86-64 `_xsave64` and `_xrstor64`.
- Inclusion is restricted to the `x86gprintrin.h` umbrella.
- The file uses `target("xsave")` to expose the instructions when they are not already enabled.

## Control Flow
After enforcing the include contract, the header conditionally enables XSAVE, defines direct builtin wrappers, adds 64-bit-specific entry points, and then unwinds the temporary target-option change.

## Dependencies
It depends on builtin hooks such as `__builtin_ia32_xsave`, `__builtin_ia32_xrstor`, `__builtin_ia32_xsetbv`, and `__builtin_ia32_xgetbv`. It also depends on x86-64 preprocessor state for the extra variants.

## Integration Points
This is part of the public x86 intrinsic ABI used by systems code, runtimes, and low-level libraries that manage XSAVE state. Backend builtin availability and this header's wrapper signatures must remain in sync.

## Risks
The header exposes privileged or state-sensitive operations, so wrong gating or naming causes immediate user-visible problems. As with the other XSAVE-family headers, balanced `push_options`/`pop_options` handling is part of the correctness contract.

## Test/Build Signals
Build signals are direct: intrinsic users must compile cleanly with or without pre-enabled XSAVE support, and 64-bit-only entry points must appear only in x86-64 builds. There is no local runtime validation.
