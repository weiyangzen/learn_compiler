# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/widen/vec-avg-run.c
## Purpose
This file is the runtime validator for the average-by-widening kernels defined in `vec-avg-template.h`. It constructs deterministic signed and unsigned input arrays, calls both floor-average and round-up-average functions, and checks the results against `floor` or `ceil` reference computations.

## Important APIs/Data Structures
The generated kernels `vavg_TYPE` and `vavg2_TYPE` come from the included `vec-avg-template.h`. The `RUNS1`, `RUNU1`, `RUNS2`, and `RUNU2` macros each allocate stack arrays, populate inputs with scaled progressions, invoke one of the generated kernels, and assert a lane-wise mathematical expectation. `SZ` is fixed at 256, and the per-type `SCALE` arguments control the numeric range spacing for each test case.

## Control Flow
`main` expands `RUN_ALL()`, which runs every signed/unsigned and floor/ceil variant in sequence. Each helper macro first populates `a`, `b`, and zeroed `dst`, then calls the target vectorizable loop function over `SZ` elements. A second loop compares the resulting destination entries with `floor((a+b)/2.0)` or `ceil((a+b)/2.0)` via `assert`, making any mismatch an immediate runtime failure.

## Dependencies
The DejaGNU driver line is `/* { dg-do run { target { riscv_v } } } */`. Key test options or gating are carried by `/* { dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=scalable -lm" } */`. Source-level dependencies are the included headers `<limits.h>`, `<math.h>`, `<assert.h>`, `"vec-avg-template.h"`. Direct dependencies are `<limits.h>`, `<math.h>`, `<assert.h>`, and the listed `vec-avg-template.h`; no other project-local helper is involved in this subset.

## Integration Points
This file is the behavior-oriented counterpart to the assembler-oriented `vec-avg-rv32gcv.c` and `vec-avg-rv64gcv.c` files in the same subset. It also relies on the scalar kernel definitions from `vec-avg-template.h`, so together the three files cover both semantic correctness and code-generation shape.

## Risks
The post-call validation loops step by `SCALE` rather than by `1`, so they emphasize the specifically initialized value positions; that is sufficient because the setup loop writes those positions contiguously through `cnt`, but it is easy to misread. The use of `floor` and `ceil` with integer-promoted expressions depends on linking libm, which is why the test explicitly adds `-lm`. Assertions give clear runtime failure, but they do not localize whether an error stems from scalar semantics, vectorization, or the math-library expectation without further debugging.

## Test/Build Signals
`/* { dg-do run { target { riscv_v } } } */` makes this a runtime test. `/* { dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=scalable -lm" } */` enables scalable RVV bits, disables the vector cost model, and links libm for the reference computations. Passing means all asserts hold across the generated average kernels; any bad lane triggers program termination.
