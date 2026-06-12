# Research: sources/gcc/gcc/config/arm/arm_mve.h

## Purpose
`arm_mve.h` is the top-level include gate for Arm M-Profile Vector Extension intrinsics. It enforces target prerequisites, brings in required base types, and hands off most intrinsic generation to a GCC pragma-driven mechanism.

## Important APIs/Data Structures
- There are no user-defined functions in this file.
- It includes `<stdint.h>`, `<stdbool.h>` for C mode, and `arm_mve_types.h`.
- `#pragma GCC arm "arm_mve.h" true|false` is the key integration surface; the boolean is selected by `__ARM_MVE_PRESERVE_USER_NAMESPACE`.

## Control Flow
- The header rejects unsupported configurations immediately:
- `#error` if `__ARM_BIG_ENDIAN` is set.
- `#error` if `__ARM_FEATURE_MVE` is not set.
- In valid configurations, it includes standard types, then `arm_mve_types.h`, then invokes the GCC ARM pragma to materialize the MVE intrinsic namespace.

## Dependencies
- Depends on predefined macros `__ARM_BIG_ENDIAN`, `__ARM_FEATURE_MVE`, and optionally `__ARM_MVE_PRESERVE_USER_NAMESPACE`.
- Depends on `arm_mve_types.h`.
- Depends on GCC support for the custom `#pragma GCC arm "arm_mve.h"` mechanism.

## Integration Points
- This is the public include most MVE users will consume.
- The pragma likely causes GCC to synthesize or expose the large intrinsic inventory described by `arm_mve_builtins.def`.
- Namespace preservation behavior is configurable through `__ARM_MVE_PRESERVE_USER_NAMESPACE`.

## Risks
- The file delegates almost all functionality to compiler pragma support, so debugging failures here requires understanding nonlocal compiler behavior.
- Big-endian rejection is hard-coded rather than feature-negotiated.
- If the pragma contract changes, the header has very little local fallback behavior.

## Test/Build Signals
- Parsing should fail with explicit diagnostics for big-endian or non-MVE targets.
- Successful tests should verify that including this header actually exposes expected MVE intrinsic names, both with and without user-namespace preservation.
- Integration coverage should confirm that `arm_mve_types.h` plus the pragma are sufficient without extra includes.
