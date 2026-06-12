# Research: sources/gcc/libffi/testsuite/libffi.call/return_dbl1.c

## Purpose
Checks `double` return handling for a mixed signature `(double, float, unsigned int, double)`. It verifies that heterogeneous arguments and a `double` result are marshalled correctly together.

## Important APIs/Data Structures
- Target `return_dbl(double, float, unsigned int, double) -> double`.
- `args` and `values` arrays contain `double`, `float`, `uint`, `double`.
- Inputs are fixed to `127.0`, `128.0`, `255`, and `512.7`.

## Control Flow
- Prepares a four-argument CIF returning `double`.
- Initializes the arguments, calls `ffi_call`, prints ffi vs direct result, and checks exact equality with the arithmetic sum.

## Dependencies
- `ffitest.h`.

## Integration Points
- Extends `return_dbl.c` into heterogeneous argument classification.
- Useful for bindings that mix integer and floating-point parameters while expecting FP return values.

## Risks
- Exact equality is used, so the test assumes identical evaluation between direct and ffi paths.
- It is a single-point sample rather than a range sweep.

## Test/Build Signals
- Prints one comparison line.
- A pass proves correct mixed-argument marshalling plus double return extraction for this signature.
