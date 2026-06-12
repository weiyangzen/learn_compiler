# Research: sources/gcc/libffi/testsuite/libffi.call/return_dbl2.c

## Purpose
Variant of the mixed `double` return test where the first two parameters are both `double`. It distinguishes FP register assignment behavior from the `float`-containing case in `return_dbl1.c`.

## Important APIs/Data Structures
- Target `return_dbl(double, double, unsigned int, double) -> double`.
- CIF argument types: `double`, `double`, `uint`, `double`.
- Uses fixed sample values `127.0`, `128.0`, `255`, and `512.7`.

## Control Flow
- Builds the CIF, populates the argument storage, invokes `ffi_call`, prints the ffi and direct results, and checks exact equality with the expected sum.

## Dependencies
- `ffitest.h`.

## Integration Points
- Complements `return_dbl1.c` by isolating how replacing the `float` with `double` changes the calling sequence.
- Part of the small cluster of focused `double` return regressions.

## Risks
- Single input combination only.
- Exact equality remains strict, though suitable for this straight-line arithmetic.

## Test/Build Signals
- One printed comparison line and one equality assertion.
- Differences between this file and `return_dbl1.c` help localize ABI issues tied specifically to `float` vs `double` parameter placement.
