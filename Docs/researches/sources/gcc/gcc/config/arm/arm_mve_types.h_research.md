# Research: sources/gcc/gcc/config/arm/arm_mve_types.h

## Purpose
`arm_mve_types.h` is a minimal support header that establishes shared scalar typedef names and triggers GCC’s MVE type-generation machinery.

## Important APIs/Data Structures
- `typedef __fp16 float16_t;`
- `typedef float float32_t;`
- `#pragma GCC arm "arm_mve_types.h"` is the key mechanism that likely injects the full MVE vector and predicate typedef set.

## Control Flow
- The header is intentionally small: include guard, two typedefs, one pragma, and end.
- There is no local feature gating; correctness depends on inclusion from a valid MVE-capable context such as `arm_mve.h`.

## Dependencies
- Depends on compiler support for `__fp16`.
- Depends on GCC support for the custom `#pragma GCC arm "arm_mve_types.h"` behavior.

## Integration Points
- `arm_mve.h` includes this file before invoking its own pragma.
- `arm_cde.h` includes this file when exposing MVE vector CDE intrinsics.
- Public MVE and MVE-adjacent headers rely on the typedef names established or generated here.

## Risks
- Most useful content is implicit in the pragma rather than explicit in the file, so local readability is low.
- If included outside the intended compiler/target context, failures may be non-obvious because the header itself contains almost no validation.
- The scalar typedef names must remain consistent with the rest of the ARM intrinsic headers.

## Test/Build Signals
- Successful inclusion tests should confirm that expected MVE vector and predicate typedefs become visible after the pragma runs.
- Compatibility tests should verify the scalar typedef names match the rest of the ARM headers.
- Because the file has no guards beyond the include guard, integration tests with `arm_mve.h` and `arm_cde.h` matter more than standalone runtime tests.
