# Research: sources/gcc/libffi/testsuite/libffi.call/return_dbl.c

## Purpose
Looped regression for returning `double` from a one-argument `double` function across a broad input range.

## Important APIs/Data Structures
- Target `return_dbl(double) -> double` doubles its input.
- CIF uses a single `ffi_type_double` argument and `ffi_type_double` return.
- Loop variable `dbl` ranges from `-127.3` up to `< 127`.

## Control Flow
- Prepares the CIF once.
- Iterates through many input values, calling `return_dbl` through `ffi_call`, printing the ffi result against the direct result, and checking `rdbl == 2 * dbl`.

## Dependencies
- `ffitest.h`.

## Integration Points
- Baseline for the `return_dbl1.c` and `return_dbl2.c` mixed-argument return tests.
- Good at catching repeated-call state issues because it reuses the same CIF over many iterations.

## Risks
- Exact `double` equality is acceptable here because the target computation is deterministic and identical, but it remains stricter than epsilon-based comparison.
- Produces a lot of stdout, which can enlarge test logs.

## Test/Build Signals
- Every iteration prints the current value pair.
- The repeated loop makes this a stronger regression test than a single sample.
