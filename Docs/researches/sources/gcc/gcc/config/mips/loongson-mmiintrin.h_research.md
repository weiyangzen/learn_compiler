# Research: sources/gcc/gcc/config/mips/loongson-mmiintrin.h

## Purpose
This header exposes Loongson MMI SIMD intrinsics as inline wrappers around GCC builtins and provides the vector typedefs used by those wrappers.

## Important APIs/Data Structures
- Compile-time gate: requires `__mips_loongson_mmi`, otherwise emits a preprocessor error.
- Vector typedefs: `uint8x8_t`, `uint16x4_t`, `uint32x2_t`, `int8x8_t`, `int16x4_t`, `int32x2_t`.
- A large set of `static __inline __always_inline__` wrappers such as `packsswh`, `packsshb`, `packushb`, `padd*`, `pandn_*`, `pavg*`, `pcmpeq*`, `pcmpgt*`, and many more farther down the file.
- All wrappers forward directly to `__builtin_loongson_*` builtins.

## Control Flow
There is almost no runtime control flow in the header. Each intrinsic is a one-step inline wrapper that translates a C call into the corresponding builtin, which the compiler then lowers to the target instruction sequence.

## Dependencies
- Depends on `<stdint.h>` and on the compiler providing the `__builtin_loongson_*` builtin family.
- Requires the target to enable Loongson MMI support via `-mloongson-mmi` or a matching `-march`.

## Integration Points
- User-facing interface for Loongson SIMD operations in C/C++ source.
- Bridges frontend-visible intrinsic names to backend builtin expansion.

## Risks
- The header assumes each wrapper maps to exactly one machine instruction modulo register moves; backend builtin expansion must honor that expectation.
- Because the file is large and repetitive, type mismatches or wrong builtin names can hide in individual wrappers.
- Availability is enforced only by the preprocessor feature macro, so target-macro consistency matters.

## Test/Build Signals
Signals include preprocessing failure when the feature is absent, successful compilation of intrinsic calls when enabled, and code-generation tests that match the expected Loongson instructions.
