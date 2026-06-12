# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vf_mulop_run.h

## Purpose
This header supplies the shared `main` routine for non-widened floating multiply-family tests. It turns a driver's macro bindings and `vf_mulop_data.h` fixtures into an executable DejaGNU run that validates multiply-accumulate style kernels numerically.

## Important APIs/data structures
The includer must provide `T`, `NAME`, `TEST_DATA`, `TEST_RUN`, and `TEST_OUT`. Internally the harness defines `TYPE_FABS` and `MAX_RELATIVE_DIFF`, extracts the scalar `f`, multiplicand vector `b`, mutable accumulator/result vector `c`, and expected vector `expect`, then checks `TEST_OUT[k]` after the generated kernel runs.

## Control flow
`main` iterates over every test row, binds local pointers into the four-slice fixture layout, invokes `TEST_RUN(T, NAME, c, b, f, N)`, and then compares each lane of `TEST_OUT` against the expected vector with a type-dependent relative tolerance. Any mismatch triggers `__builtin_abort` with no recovery path.

## Dependencies
The only direct include is `math.h`, but the real dependencies are the driver-provided macros and the four-slice layout exported by `vf_mulop_data.h`. The caller also decides what `TEST_OUT` refers to; most drivers bind it to the same accumulator array that is passed into the generated kernel.

## Integration points
This file is included last by all `vf_vfmacc`, `vf_vfmsub`, `vf_vfnmadd`, and related non-widening runtime drivers. It is the bridge that converts macro-generated kernels from `vf_mulop.h` into actual regression tests for RVV fused or multiply-update style lowering.

## Risks
Unlike `vf_binop_run.h`, this harness does not print diagnostics before aborting, so failures are less self-describing. The `TEST_OUT` indirection gives drivers flexibility but also introduces one more place to misbind the live result buffer, and expected values near zero again tighten the effective tolerance because the comparison is purely relative.

## Test/build signals
This header contains no `dg-*` directives on its own. Successful downstream `dg-do run` executions, with no `__builtin_abort`, are the only validation signal it emits.
