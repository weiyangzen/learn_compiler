# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/vneg-run.c

## Purpose
Executes the negation kernels from `vneg-template.h` for signed integers plus float/double and checks exact per-element results.

## Important APIs/Data Structures
Runtime logic is driven by the macros `RUN` and `RUN_ALL`, with comparison handled by `assert`.

## Control Flow
For each enabled type, a local array of size `255` is filled with the signed pattern `i - 127`, passed to `vneg_<TYPE>` in-place, and then validated element-by-element against the scalar expression `-(i - 127)`.

## Dependencies
Headers/includes: `vneg-template.h`, `assert.h`. Key test options: `-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl -ffast-math`.

## Integration Points
The run file integrates directly with the template header and DejaGnu target gating. The Zvfh-only variant narrows coverage to _Float16 so the test can explicitly depend on half-precision support.

## Risks
The assertions use exact equality, which is appropriate for pure sign inversion but would become fragile if the loop body ever changed to involve rounding or exceptional values. Like the sqrt runs, the call is intentionally in-place and therefore also exercises alias-safe loop generation.

## Test/Build Signals
Test mode is `unspecified`. DejaGnu options: `-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl -ffast-math`. Scan/build signals: No explicit dg-final scan appears in the file.
