# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-args-2-run.c

## Purpose
This runtime driver attempts to prove that the variadic RVV argument path in `abi-call-args-2.c` produces the expected reduced sum across eight vector arguments.

## Important APIs/Data Structures
The file builds eight `vint8m1_t` vectors with `__riscv_vmv_v_x_i8m1`, calls `va_callee`, and compares the returned `int8_t` against a VL-scaled expected sum.

## Control Flow
The `va_caller` helper creates one vector per constant 1 through 8, passes them to `va_callee`, and returns the equality result. `main` then aborts based on that boolean result.

## Dependencies
The file depends on `abi-call-args-2.c` through `dg-additional-sources`, `riscv_vector.h`, and basic runtime support from `stdlib.h` and `stdbool.h`.

## Integration Points
This is meant to be the semantic check that the variadic marshaling logic still reconstructs real `vint8m1_t` values when consumed by `va_arg`.

## Risks
The harness itself deserves attention: as written, `main` aborts when `va_caller()` returns true, so the polarity of the runtime oracle looks suspicious. Independent of that, a real ABI regression would manifest as a wrong reduced sum rather than a compile-time failure.

## Test/Build Signals
options: "-O1"  extra directives: abi-call-args-2.c 
