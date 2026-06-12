# Research: sources/gcc/libffi/testsuite/libffi.call/float.c

## Purpose
Basic mixed floating-point argument test. It ensures libffi passes `float`, `double`, and `long double` arguments correctly and returns the expected integer result.

## Important APIs/Data Structures
- Test function `floating(int, float, double, long double) -> int`.
- CIF signature uses `ffi_type_sint`, `ffi_type_float`, `ffi_type_double`, and `ffi_type_longdouble`.
- Result captured in `ffi_arg rint`.

## Control Flow
- Configures a four-argument CIF with integer return.
- Initializes scalar inputs, computes the expected result via a direct call, and then calls the same function with `ffi_call`.
- Prints both values and asserts they are equal.

## Dependencies
- `ffitest.h` and libffi's long-double support.
- Standard math conversions inside the test function.

## Integration Points
- Baseline for the more specialized `float1.c` through `float4.c` and `float_va.c` regressions.
- Helps verify that the default ABI's floating-point register conventions line up with libffi's marshalling.

## Risks
- Long-double handling is historically platform-sensitive.
- The direct call is evaluated twice, but the function is pure so this is safe.

## Test/Build Signals
- Prints `<ffi result> vs <direct result>`.
- A passing run proves both argument marshalling and integer return extraction for mixed FP types.
