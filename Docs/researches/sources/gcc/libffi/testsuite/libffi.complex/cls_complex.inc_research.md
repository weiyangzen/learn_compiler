# Research: sources/gcc/libffi/testsuite/libffi.complex/cls_complex.inc

## Purpose
Shared closure test body that round-trips a single `_Complex T_C_TYPE` through generated closure code and checks that the returned complex value matches the incoming one exactly.

## Important APIs/Data Structures
- `cls_ret_complex_fn`: closure callback that copies one complex argument from `args[0]` into `resp` and prints both views.
- `cls_ret_complex`: typed function-pointer alias for calling the generated closure as a native function.
- `T_FFI_TYPE`, `T_C_TYPE`, `T_CONV`: variant macros provided by the type-definition include.

## Control Flow
1. Prepare a one-argument CIF whose argument and return type are both the selected complex `ffi_type`.
2. Bind `cls_ret_complex_fn` to a closure using `ffi_prep_closure_loc`.
3. Call the generated entry point with a literal complex number and verify the returned value is unchanged.

## Dependencies
- Depends on `ffitest.h`, `<complex.h>`, and a variant-specific `complex_defs_*.inc` include.
- Exercises closure-generated complex return handling rather than `ffi_call`.
- Uses exact complex equality, so it expects bitwise-stable round-tripping for the chosen type.

## Integration Points
- Shared by the `cls_complex_{double,float,longdouble}.c` wrappers.
- Provides minimal closure coverage for standalone complex arguments and returns.
- Useful as a sanity check before the more elaborate complex-struct and variadic tests.

## Risks
- Complex return classification is architecture-sensitive, especially for `long double complex`.
- Because the closure just copies the value, any mismatch is almost certainly in libffi’s marshaling rather than test logic.
- Exact equality is appropriate here but would be brittle if future variants introduced arithmetic instead of copying.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Includes: `ffitest.h`, `complex.h`.
