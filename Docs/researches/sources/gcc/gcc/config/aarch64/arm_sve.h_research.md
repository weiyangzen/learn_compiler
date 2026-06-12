# Research: sources/gcc/gcc/config/aarch64/arm_sve.h

## Purpose
Acts as GCC's public AArch64 SVE umbrella header. It pulls in helper type headers and delegates the real intrinsic/type declaration set to GCC through a target-specific pragma.

## Important APIs/Data Structures
Key interfaces are `#include <arm_private_fp8.h>`, `#include <arm_private_neon_types.h>`, `#include <arm_bf16.h>`, and `#pragma GCC aarch64 "arm_sve.h"`. The file itself intentionally does not spell out SVE vector typedefs or builtin prototypes.

## Control Flow
There is no runtime behavior. Include guards and helper includes establish prerequisites, then the pragma asks the compiler to inject the SVE API surface.

## Dependencies
Depends on `stdint.h`, the private FP8/type helper headers, `arm_bf16.h`, and compiler support for the AArch64 pragma-based intrinsic generation path.

## Integration Points
This header is the entry point for user SVE code and for other Arm public headers like `arm_sme.h`. It must stay aligned with GCC backend builtin definitions and type encodings.

## Risks
Almost all logic is externalized into the compiler, so header readability does not reflect actual complexity. Backend/header skew would surface as missing declarations, wrong overload sets, or type mismatches in user code.

## Test/Build Signals
Compile-only intrinsic suites are the primary signal: inclusion, typechecking, overload resolution, and builtin lowering. The header also indirectly checks private helper header contracts because it includes them unconditionally.
