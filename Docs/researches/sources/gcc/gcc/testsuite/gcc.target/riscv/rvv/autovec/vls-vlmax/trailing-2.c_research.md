# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/trailing-2.c

## Purpose
This compile-only test checks that a floating-point vector literal with a short unique prefix and a repeated trailing fill value is lowered using chained slide-one-up operations instead of scalar element stores.

## Important APIs/Data Structures
- Vector typedef `v16df` fixes the test at 128 bytes / 16 lanes.
- The `noipa` helper function keeps the initializer pattern visible to the optimizer and backend.
- A scalar output pointer is cast back to the vector type and receives the constructed value in one store.

## Control Flow
The helper function accepts four scalars, constructs a 16-lane vector with the first three lanes unique and the remainder equal to `d`, then writes the vector to `out`. The test never runs; it succeeds only if the backend emits the expected number of slide-one-up instructions.

## Dependencies
- Includes <stdint-gcc.h>.
- Depends on RVV compile options with `-mrvv-vector-bits=zvl` and `-mrvv-max-lmul=m8`.
- Uses DejaGnu assembler scanning for instruction-count validation.

## Integration Points
This file is the compile-shape half of a pair: the corresponding `trailing_run-*` test reuses the same function body to validate semantics at runtime.

## Risks
- The exact count of three slide-one-up operations is a backend implementation detail and could change with new combine rules.
- The file assumes the vector literal remains visible after optimization because of `noipa`.
- No direct runtime check is present here, so semantic regressions could be missed if the assembly shape still matches.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-additional-options "-march=rv64gcv -mabi=lp64d -mrvv-max-lmul=m8 -mrvv-vector-bits=zvl" } */`
- `/* { dg-final { scan-assembler-times {vfslide1up\.vf\tv[0-9]+,\s*v[0-9]+,\s*[a-x0-9]+} 3 } } */`
