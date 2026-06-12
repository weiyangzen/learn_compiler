# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-cmp2-runnable.c

## Purpose
This file is a GCC testsuite runtime testcase named `float128-cmp2-runnable.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `run` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is main. Scenario-shaping compiler options include -O2 -mdejagnu-cpu=power9 .

## Important APIs/data structures
- Function definitions in the file: main.
- Target-facing builtin or intrinsic entry points: __builtin_nanq, __builtin_nansq, __builtin_nan, __builtin_nans, __builtin_vec_scalar_cmp_exp_eq, __builtin_vec_scalar_cmp_exp_lt, __builtin_vec_scalar_cmp_exp_gt, __builtin_vec_scalar_cmp_exp_unordered.

## Control flow
- Execution flows through `main` or small runtime helpers, prepares representative inputs, and uses `abort` or `__builtin_abort` to turn mismatches into hard test failures.
- Observable flow-shaping constructs in the raw source include 16 `if` condition(s).
- Named function entry points participating directly in this flow are main.

## Dependencies
- DejaGnu action and target gating come from `dg-do run` with effective-target requirements ppc_float128_hw.
- In-source compiler-option dependencies: -O2 -mdejagnu-cpu=power9 .
- Source-level include dependencies: <stdio.h>.
- Local macro definitions that shape the testcase: NAN_Q, SNAN_Q, NAN, SNAN.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Source calls to __builtin_nanq, __builtin_nansq, __builtin_nan, __builtin_nans, __builtin_vec_scalar_cmp_exp_eq, __builtin_vec_scalar_cmp_exp_lt, __builtin_vec_scalar_cmp_exp_gt, __builtin_vec_scalar_cmp_exp_unordered bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Runtime coverage is narrow and hand-picked; the test proves the listed values or loops, not the full numeric, aliasing, or ABI surface of the targeted feature.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O2 -mdejagnu-cpu=power9 .
- Effective-target gating: ppc_float128_hw.
- The main success signal is successful compilation, assembly, linking, or execution under the requested target/options, with little extra post-processing in the harness.
