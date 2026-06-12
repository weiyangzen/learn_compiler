# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/trailing_run-2.c

## Purpose
This runtime test validates the semantics of the paired floating-point trailing-initializer helper by checking the exact lane contents produced in memory.

## Important APIs/Data Structures
- Includes the paired compile-time helper source `trailing-2.c` to reuse its vector typedef and constructor function.
- Allocates a scalar array sized from `sizeof (vector_type) / sizeof (element_type)` and treats it as the observable result buffer.
- `__builtin_abort` is the failure mechanism for per-lane mismatches.

## Control Flow
The `main` function seeds four scalar inputs, calls the helper, then walks every output lane. Index 0 must equal `a`, index 1 must equal `b`, index 2 must equal `c`, and every remaining lane must equal `d`.

## Dependencies
- Requires a `riscv_v` runtime target.
- Inherits the helper function and vector typedefs from the included source file.
- Uses optimized compilation (`-O3`) with `-mrvv-vector-bits=zvl` and `-mrvv-max-lmul=m8`.

## Integration Points
This file closes the loop for the compile-only trailing test by proving that the generated constructor still produces the intended values when executed on an RVV-enabled target.

## Risks
- Execution depends on working RVV runtime support in the simulator or hardware used by the testsuite.
- The harness validates final values only; it does not confirm the slide-one-up code shape checked by the compile-time partner.
- Floating-point equality in `trailing_run-2.c` assumes the literal values survive exactly through the roundtrip.

## Test/Build Signals
- `/* { dg-do run { target { riscv_v } } } */`
- `/* { dg-options "-mrvv-vector-bits=zvl -O3 -mrvv-max-lmul=m8" } */`
