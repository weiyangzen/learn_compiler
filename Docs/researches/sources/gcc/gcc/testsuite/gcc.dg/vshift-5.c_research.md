# Research: sources/gcc/gcc/testsuite/gcc.dg/vshift-5.c

## Purpose
This runtime test validates repeated scalar left shifts over a small `long long` array, using both fixed and variable shift counts in several function shapes.

## Important APIs/data structures
- Global array `long long a[16];`.
- Kernels `f1`, `f2`, `f2a`, `f2b`, and `f3` load four elements into temporaries, shift them, and store them back.
- `noinline, noclone` attributes keep the kernels intact as distinct optimization units.

## Control flow
- `main()` initializes `a[0..3]` to `4, 3, 2, 1`.
- It calls each kernel in sequence and checks the array contents after every call.
- Expected results are expressed as cumulative left-shift expressions; any mismatch aborts.

## Dependencies
- Depends on `abort()`.
- The kernels intentionally use scalar temporaries to exercise combine/vectorization decisions on straight-line code rather than loops.

## Integration points
- Complements the loop-based `vshift-*` tests with basic-block shift patterns and mixed fixed/variable shift counts.

## Risks
- Only the first four array elements are used, so the array is larger than necessary.
- Focuses only on left shifts.

## Test/build signals
- `dg-do run`.
- `dg-options "-O3"`.
- Runtime pass if every post-call array state matches the cumulative expected shifts.
