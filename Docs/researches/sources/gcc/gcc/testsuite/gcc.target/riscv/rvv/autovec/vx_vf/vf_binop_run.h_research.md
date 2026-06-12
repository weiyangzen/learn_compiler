# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vf_binop_run.h

## Purpose
This header provides the shared runtime harness for non-widening floating vector-scalar binary tests. Driver files include it last so that its `main` function can execute the generated kernel against the per-operation datasets from `vf_binop_data.h`.

## Important APIs/data structures
It expects the includer to define `T`, `NAME`, `TEST_DATA`, and `TEST_RUN`. Internally it defines `TYPE_FABS` to dispatch between `fabs` and `fabsf`, `MAX_RELATIVE_DIFF` to set type-specific tolerances, a stack `out[N]` result buffer, and a `main` routine that walks the fixture table and reports mismatches with `printf` before calling `__builtin_abort`.

## Control flow
`main` iterates over every row in `TEST_DATA`, extracts the scalar operand from `TEST_DATA[i][0][0]`, the vector input from `TEST_DATA[i][1]`, and the expected result from `TEST_DATA[i][2]`. It invokes `TEST_RUN(T, NAME, out, in, f, N)`, then performs an element-wise relative-error check; any element beyond tolerance prints the failing indices and values and aborts immediately.

## Dependencies
System dependencies are `math.h` and `stdio.h`. Macro dependencies are stricter: the includer must provide the type alias, fixture binding, and generated kernel macro; it must also guarantee that `N` and the shape of `TEST_DATA` match the layout used here.

## Integration points
This header is the execution back-end for files like `vf_vfadd-run-1-f32.c` and `vf_vfrdiv-run-1-f16.c`. Those drivers contribute only operation-specific macro bindings; this file contributes the actual runtime coverage and therefore turns template instantiations into DejaGNU `dg-do run` tests.

## Risks
The tolerance is purely relative to `expect[k]`, so expected values near zero create a stricter gate than large-magnitude values. The harness assumes the data header uses the exact slice ordering it hard-codes, and `_Float16` comparisons rely on `fabsf` plus a much looser threshold than `float` or `double`.

## Test/build signals
This header contains no `dg-*` directives itself. Build and test success are inferred from downstream driver binaries completing without `printf` diagnostics or `__builtin_abort`.
