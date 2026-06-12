# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/defines.h

## Purpose
This header centralizes feature toggles and size/alignment constants for the AVX512FP16 ABI tests. It lets the sub-suite generate many structurally similar checks while sharing one authoritative view of which scalar, vector, and aggregate cases should be compiled.

## Important APIs/Data Structures
Key definitions include typedef helpers like `ulonglong`/`ldouble`, enablement macros such as `DEFINED_DEFINES_H`, `CHECK_LONG_DOUBLE`, `CHECK_M64_M128`, `CHECK_COMPLEX`, `CHECK_LARGER_STRUCTS`, `CHECK_FLOAT_DOUBLE_PASSING`, `CHECK_LARGER_UNION_PASSING`, `CHECK_VARARGS`, `CHECK_LARGE_SCALAR_PASSING`, `TYPE_SIZE_CHAR`, `TYPE_SIZE_SHORT`, `TYPE_SIZE_INT`, and the `TYPE_SIZE_*` / `TYPE_ALIGN_*` constant families. The local `assert`, `ATTRIBUTE_UNUSED`, and `PACKED` macros are also part of the test contract because many generated cases rely on them.

## Control Flow
The file has no runtime control flow. Its effect is compile-time: other tests include it, branch on the `CHECK_*` feature macros, and instantiate size/alignment or ABI cases using the shared constants.

## Dependencies
Dependencies are <immintrin.h> and compiler support for the types named in the constants, including `__float128`, `_Float16`, and vector types when the corresponding feature macros are enabled.

## Integration Points
`defines.h` is the configuration spine of the fp16 ABI directory. Mismatches here would ripple through generated aggregate tests, size/alignment assertions, and register-passing expectations.

## Risks
Because the sizes and alignments are hand-maintained macros rather than queried values, they can drift from reality if the ABI or compiler type implementation changes. The file also embeds placeholder return descriptions like `???`, which signals incomplete modeling for some optional types.

## Test/Build Signals
The main build signal is successful inclusion and successful assertion checks in the tests that consume these macros. The density of `CHECK_*`, `TYPE_SIZE_*`, and `TYPE_ALIGN_*` definitions is itself the intended maintenance surface.
