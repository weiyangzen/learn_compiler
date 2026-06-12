# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vf_mulop_data.h

## Purpose
This header stores the golden datasets for floating multiply-family runtime tests. It decouples the numerically interesting cases from the tiny driver files so a single source of truth can feed fused multiply-add, fused multiply-subtract, and negated accumulate variants across `_Float16`, `float`, and `double`.

## Important APIs/data structures
The public contract is `N=16`, `TEST_MULOP_DATA(T, NAME)`, and `TEST_MULOP_DATA_WRAP(T, NAME)`. Each exported object has shape `[][4][N]` and is consumed as four logical slices: scalar operand, multiplicand vector, accumulator/input-output vector, and expected output vector. Operation names present in this header include `NAME`, `add`, `sub`, `nadd`, `nsub`.

## Control flow
Like `vf_binop_data.h`, this file has no runtime logic. Driver files bind `TEST_DATA` to the correct array, and `vf_mulop_run.h` iterates through the rows, handing the second and third slices to the generated kernel while comparing the mutated accumulator buffer against the expected fourth slice.

## Dependencies
The file is self-contained data, but it depends on consumers honoring the exact row layout and `N` value. Because the shared run harness uses `TEST_OUT` to identify the live result buffer, any caller that binds the wrong slice order or aliases the wrong vector will invalidate the test.

## Integration points
This header feeds drivers such as `vf_vfmacc-run-1-f16.c`, `vf_vfmsac-run-1-f64.c`, and `vf_vfnmadd-run-1-f32.c`. It therefore anchors the semantic validation side of GCC's RVV floating multiply/accumulate autovectorization coverage.

## Risks
The four-slice layout is denser and easier to misbind than a dedicated struct would be. Many values are chosen to stress sign handling, small magnitudes, and fused-style update patterns, so a silent data-edit regression can masquerade as a backend codegen issue. The tolerance policy lives elsewhere, which means future data changes must remain compatible with `vf_mulop_run.h`.

## Test/build signals
There are no local `dg-*` directives. The operative signal is downstream run-pass behavior: generated kernels must transform the input and accumulator slices into the expected output slice without tripping the harness's relative-error checks.
