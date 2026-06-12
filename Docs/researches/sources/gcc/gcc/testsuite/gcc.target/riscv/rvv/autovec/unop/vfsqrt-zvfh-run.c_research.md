# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/vfsqrt-zvfh-run.c

## Purpose
Runs the sqrt kernels from `vfsqrt-template.h` and checks numerical correctness for _Float16 only over a linear input range.

## Important APIs/Data Structures
Important macros are `RUN` and `RUN_ALL`. Runtime checking uses `__builtin_fabs`, `__builtin_sqrt`.

## Control Flow
The test allocates local arrays of size `255` for each covered type, fills each lane with its index value, calls the corresponding `vsqrt_<TYPE>` kernel in-place, and aborts if any absolute error exceeds `EPS=1e-5`.

## Dependencies
Headers/includes: `vfsqrt-template.h`. Key test options: `-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl -ffast-math`.

## Integration Points
This run test reuses the template-generated worker functions and relies on DejaGnu run gating (`unspecified`). The file also instantiates _Float16 locally because half-precision linkage requires Zvfh support.

## Risks
The numeric threshold is intentionally simple rather than ulp-based, so it is more of a vectorization/correctness smoke test than a strict libm accuracy test. The in-place call pattern also assumes source and destination aliasing is safe for the generated loop.

## Test/Build Signals
Test mode is `unspecified`. DejaGnu options: `-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl -ffast-math`. Scan/build signals: No explicit dg-final scan appears in the file.
