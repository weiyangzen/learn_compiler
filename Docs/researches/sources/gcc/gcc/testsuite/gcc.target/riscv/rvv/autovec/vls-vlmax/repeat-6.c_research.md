# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat-6.c

## Purpose
This compile-only test checks repetition built from two global byte variables rather than function parameters. It verifies that the same efficient scalar-pack strategy works when values are loaded from globals.

## Important APIs/Data Structures
The file defines byte-vector types `vnx2qi` through `vnx128qi`, globals `int8_t a = -33;` and `int8_t b = -123;`, and functions `f_vnx2qi` through `f_vnx128qi` that repeat those globals into vector literals.

## Control Flow
Each helper is straight-line: read globals conceptually through the initializer, construct a repeated vector, and store it. The assembly checks match the same strategy as `repeat-1.c`: seven `vmv.v.x`, six `slli`, six `or`, and one `vslide1down.vx`.

## Dependencies
Dependencies are `<stdint-gcc.h>`, GCC vector literals, global-scalar lowering, and RV32GCV compilation. `noipa` ensures stable function bodies.

## Integration Points
This file rounds out the repetition suite by testing non-parameter scalar sources. `repeat_run-6.c` confirms that the generated vectors contain the expected global values.

## Risks
Global loads introduce a different frontend/optimizer path from parameter passing, so failures here may not reproduce in the earlier repetition tests. The exact assembly counts are still strategy-specific.

## Test/Build Signals
Compilation succeeds when the expected instruction counts are met. No runtime execution occurs in this file.
