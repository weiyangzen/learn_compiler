# Research: sources/gcc/gcc/config/mingw/mingw-stdint.h

## Purpose
This header defines the `<stdint.h>` primitive type mapping used by GCC when targeting MinGW environments.

## Important APIs/Data Structures
- Fixed-width mappings: `INT8_TYPE`, `INT16_TYPE`, `INT32_TYPE`, `INT64_TYPE`, and unsigned variants.
- Least/fast-width mappings: `INT_LEAST*`, `UINT_LEAST*`, `INT_FAST*`, `UINT_FAST*`.
- Pointer-sized mappings: `INTPTR_TYPE` and `UINTPTR_TYPE`, with a special-case override for `TARGET_AARCH64_MS_ABI`.
- `SIG_ATOMIC_TYPE` is fixed as `"int"`.

## Control Flow
This file is declarative. GCC's stdint generation machinery reads these macros to synthesize target-correct typedefs for hosted headers and builtins.

## Dependencies
- Depends on target conditionals like `TARGET_AARCH64_MS_ABI` and `TARGET_64BIT`.
- Consumed by GCC header-generation logic rather than by end-user code directly.

## Integration Points
- Integrates with GCC's notion of standard integer types for the MinGW target family.
- Encodes ABI-sensitive pointer-width behavior shared by 32-bit, 64-bit, and AArch64 MS ABI configurations.

## Risks
- These macros define language-visible ABI types. Any mismatch with the actual runtime/headers causes widespread incompatibility.
- The AArch64 MS ABI branch is easy to overlook because it bypasses the general `TARGET_64BIT` logic.

## Test/Build Signals
Primary signals are correct generation/compilation of `<stdint.h>` consumers and ABI tests that validate `intptr_t`, `uintptr_t`, and fixed-width typedef sizes on MinGW targets.
