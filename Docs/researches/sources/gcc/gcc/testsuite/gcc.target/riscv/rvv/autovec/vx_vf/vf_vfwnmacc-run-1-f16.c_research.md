# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vf_vfwnmacc-run-1-f16.c

## Purpose
This file is a widened floating multiply-family runtime test driver in the GCC RISC-V RVV autovectorization testsuite. It does not define bespoke logic; instead it binds operation-specific macros for `vf_vfwnmacc-run-1-f16.c` and then pulls in shared templates and a common execution harness.

## Important APIs/data structures
The important configuration symbols are `NAME`=nacc, `OP`=+, `NEG`=-, `T1`=_Float16, `T2`=float, `LIMIT`=-32768. It includes `vf_mulop.h`, `vf_mulop_widen_run.h` and expands macro generators such as `DEF_VF_MULOP_WIDEN_CASE_0_WRAP`, which emit the actual kernel and connect it to synthetic widened inputs from `vf_mulop_widen_run.h`.

## Control flow
Compilation proceeds top-to-bottom: DejaGNU directives set the target and cost model, the driver includes the template header, `#define`s the operation/type aliases, expands one generator macro, binds `TEST_RUN` and sometimes `TEST_DATA` or `TEST_OUT`, and finally includes `vf_mulop_widen_run.h`. The included harness contributes `main` and either table-driven relative-tolerance checks or exact widened assertions.

## Dependencies
Local includes: `vf_mulop.h`, `vf_mulop_widen_run.h`. DejaGNU directives constrain execution and code generation: `/* { dg-do run { target { riscv_v } } } */`, `/* { dg-require-effective-target riscv_v_ok } */`, `/* { dg-require-effective-target riscv_zvfh_ok } */`, `/* { dg-add-options "riscv_v" } */`, `/* { dg-add-options "riscv_zvfh" } */`, `/* { dg-additional-options "--param=fpr2vr-cost=0" } */`.

## Integration points
This driver integrates the local template headers with GCC testsuite execution. It is one leaf in the `vx_vf` folder's one-file-per-operation strategy, where each file names a single RVV vector-scalar pattern and lets the common harness prove semantic correctness on actual target runs.

## Risks
The file is thin, so most risk is contract drift: if the macro names, data layout, or harness signature change, this driver will silently instantiate the wrong kernel or fail to build. Half-precision variants additionally depend on `riscv_zvfh` availability, and widened variants rely on exact scalar/vector agreement after promotion rather than on tolerant comparisons.

## Test/build signals
Test mode is driven by `/* { dg-do run { target { riscv_v } } } */`, `/* { dg-require-effective-target riscv_v_ok } */`, `/* { dg-require-effective-target riscv_zvfh_ok } */`, `/* { dg-add-options "riscv_v" } */`, `/* { dg-add-options "riscv_zvfh" } */`, `/* { dg-additional-options "--param=fpr2vr-cost=0" } */`. There are no explicit assembler scans here; success means the `dg-do run` binary executes without `assert` failures or `__builtin_abort` in the shared harness.
