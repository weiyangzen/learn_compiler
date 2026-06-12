# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/calling-convention-run-6.c

## Purpose
This runtime ABI test checks that a function accepting nine vector arguments and returning one vector can execute correctly for a type spelled `v2df`, but the typedef in-file is actually `long long` rather than `double`.

## Important APIs/Data Structures
- The file defines a local vector typedef and a simple `add` function that sums all nine vector arguments elementwise.
- Each argument vector is initialized to all ones, making the expected result vector all nines.
- `__builtin_abort` is used for any per-lane mismatch.

## Control Flow
The `main` function builds nine identical vectors, calls `add`, then iterates across every lane and checks that the returned vector contains the value `9` in each position. This exercises both argument passing and return value handling for the chosen vector type.

## Dependencies
- Requires a `riscv_v` runtime target and scalable RVV mode.
- Uses `-fno-vect-cost-model` to avoid unrelated heuristics interfering with the very small test body.
- Is self-contained and does not include the macro-heavy `def.h` support layer.

## Integration Points
These runtime checks complement the compile-time calling-convention tests by proving that at least one real call path with many vector arguments still behaves correctly when executed.

## Risks
- In `calling-convention-run-6.c`, the typedef name suggests double lanes, but the declaration uses `long long`; the float literals are therefore converted to integers, making the test more of an integer ABI check than a true double-vector runtime check.
- The test validates correctness for a single arithmetic kernel only; it does not inspect register or stack placement directly.
- Runtime availability of RVV support is required for the test to execute at all.

## Test/Build Signals
- `/* { dg-do run { target { riscv_v } } } */`
- `/* { dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=scalable" } */`
