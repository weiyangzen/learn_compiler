# Research: sources/gcc/libffi/testsuite/libffi.complex/complex.inc

## Purpose
Shared `ffi_call` test body for a function that accepts a complex number, an integer, and an integer pointer, mutates both the complex value and the pointee, and returns the transformed complex result.

## Important APIs/Data Structures
- `f_complex`: converts the real component to `-2 * real(c)`, increments the imaginary component, and adds `x` into `*py`.
- `ffi_prep_cif` and `ffi_call`: prepare and invoke a fixed-arity call whose first argument and return type are both complex.
- `T_FFI_TYPE`, `T_C_TYPE`, `T_CONV`: variant macros selected by the wrapper file.

## Control Flow
1. Prepare a three-argument CIF with complex, `int`, and pointer parameters plus a complex return type.
2. Initialize the complex input and integer/pointer state, then invoke `f_complex` through `ffi_call`.
3. Print the resulting complex value and pointer-updated state, then verify the transformed components and side effect.

## Dependencies
- Depends on `ffitest.h`, `<complex.h>`, and a `complex_defs_*` variant include.
- Requires libffi to marshal complex values, integers, and pointers together in one fixed-arity call.
- Uses `T_CONV` so float-based variants print safely through the default `printf` promotions.

## Integration Points
- Shared by `complex_double.c`, `complex_float.c`, and `complex_longdouble.c`.
- Provides the basic caller-side complex-number regression that the other shared complex files build upon.
- Shows that libffi can handle both value returns and pointer side effects in the same call.

## Risks
- Complex ABI bugs can show up as swapped real/imaginary parts, wrong register classes, or dropped pointer side effects; this file can expose all three.
- Different complex precisions may be lowered differently by backends, so the wrappers are needed even though the logic is shared.
- The test assumes exact arithmetic on small literals; if a backend corrupts representation, the checks fail immediately.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Includes: `ffitest.h`, `complex.h`.
