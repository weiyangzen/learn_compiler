# Research: sources/gcc/gcc/config/arc/arc-simd.h

## Purpose
This public header exposes ARC SIMD intrinsics and related register constants to C/C++ source code. It is the user-facing layer that maps friendly names like `_vaddw` onto GCC ARC builtin functions and declares the vector types those builtins use.

## Important APIs/Data Structures
- Compile-time guard `#ifndef __ARC_SIMD__` enforces that callers enable SIMD support with `-msimd`.
- Defines integer register constants `_IREG_I0` through `_IREG_I7` and DMA configuration register constants `_DMA_REG_DR0` through `_DMA_REG_DR7` with multiple semantic aliases.
- Declares vector typedefs `__v4si` and `__v8hi` using `__attribute__((vector_size(16)))`.
- Provides a large synonym table mapping intrinsic-style names such as `_vaddw`, `_vmulw`, `_vld128`, and `_vst64` to backend builtins `__builtin_arc_*`.

## Control Flow
- User source includes the header, which first validates that SIMD support is enabled.
- The preprocessor then exposes constants, vector types, and macro aliases.
- During compilation, uses of the aliases lower to ARC builtins, which the backend matches to SIMD instruction patterns.

## Dependencies
- Depends on the ARC backend defining `__ARC_SIMD__` and providing the referenced `__builtin_arc_*` builtin set.
- The vector types assume the ARC mode inventory includes the required 128-bit vector modes declared elsewhere.

## Integration Points
- This header is the external API counterpart to backend builtin and mode support.
- It ties together frontend-visible macros from `arc-c.def`, vector modes from `arc-modes.def`, and ARC builtin lowering implemented in the compiler.

## Risks
- Because the aliases are pure macros, missing or renamed builtins will surface as compile failures in user code rather than internal compiler errors.
- The API surface is broad and effectively frozen for compatibility once exposed to user programs.
- The `-msimd` gate is important; compiling without it intentionally hard-fails rather than silently generating non-SIMD code.

## Test/Build Signals
- Header-level smoke tests should confirm inclusion fails without `-msimd` and succeeds with it.
- End-to-end target tests should compile representative intrinsic calls and verify builtin lowering for arithmetic, memory, DMA, and video-oriented operations.
