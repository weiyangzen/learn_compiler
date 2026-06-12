# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/avl_prop-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `avl_prop-1.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl`. DejaGNU drives it as a `compile` case, and the embedded directives define the RVV-specific pass condition. It exists to lock down AVL propagation between `vsetvl` producers and RVV intrinsic consumers. The file focuses on how GCC schedules or reuses `vsetvli` and `vsetivli` around RVV intrinsics rather than on broad algorithmic behavior. The visible callable surface in the file is foo. Scenario-shaping compiler options include -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2.

## Important APIs/data structures
- Function definitions in the file: foo.
- Direct include dependencies that provide the effective API: "riscv_vector.h".
- RVV intrinsic surface exercised directly in this file: __riscv_vsetvl_e8mf4, __riscv_vle32_v_i32m1, __riscv_vadd_vv_i32m1, __riscv_vsetvlmax_e32m1, __riscv_vse32_v_i32m1.

## Control flow
- The source constructs one or more intrinsic kernels whose loads, stores, mask operations, and loop shapes force the `vsetvl` pass to make a specific configuration or reuse decision.
- Raw source flow-shaping constructs include 1 `for` loop(s).
- Final validation is partly delegated to scan directives such as vsetvli, vsetvli\s+[a-x0-9]+,\s*[a-x0-9]+,\s*e8,\s*mf4,\s*t[au],\s*m[au], vsetvli\s+zero,\s*[a-x0-9]+,\s*e32,\s*m1,\s*t[au],\s*m[au], vsetvli\s+[a-x0-9]+,\s*zero,\s*e32,\s*m1,\s*t[au],\s*m[au], so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2.
- Source-level include dependencies: "riscv_vector.h".
- The test family depends on `riscv_vector.h` intrinsics mapping cleanly into RVV builtins and on the VSETVL optimization pass preserving the intended AVL/value-flow relationship.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vsetvli, vsetvli\s+[a-x0-9]+,\s*[a-x0-9]+,\s*e8,\s*mf4,\s*t[au],\s*m[au], vsetvli\s+zero,\s*[a-x0-9]+,\s*e32,\s*m1,\s*t[au],\s*m[au], vsetvli\s+[a-x0-9]+,\s*zero,\s*e32,\s*m1,\s*t[au],\s*m[au], which couples the testcase to RVV instruction selection, calling-convention lowering, or `vsetvl` optimization.
- It also depends on neighboring fixture headers such as "riscv_vector.h", which provide shared macros, data layouts, or scenario bodies.
- These kernels integrate most directly with the middle-end and backend RVV pipeline because the observable result is the count and form of `vsetvli` or `vsetivli` instructions after optimization.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vsetvli, vsetvli\s+[a-x0-9]+,\s*[a-x0-9]+,\s*e8,\s*mf4,\s*t[au],\s*m[au], vsetvli\s+zero,\s*[a-x0-9]+,\s*e32,\s*m1,\s*t[au],\s*m[au], vsetvli\s+[a-x0-9]+,\s*zero,\s*e32,\s*m1,\s*t[au],\s*m[au] while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can stay invisible if the emitted pattern still matches.
- Exact `vsetvli`/`vsetivli` counts can be sensitive to scheduler, vectorizer, or cleanup-pass improvements, which makes the tests good regressors but also somewhat brittle across intended backend tuning.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {vsetvli} 3 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-O1" no-opts "-g" no-opts "-funroll-loops" } } } } */, /* { dg-final { scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*[a-x0-9]+,\s*e8,\s*mf4,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-O1" no-opts "-g" no-opts "-funroll-loops" } } } } */, /* { dg-final { scan-assembler-times {vsetvli\s+zero,\s*[a-x0-9]+,\s*e32,\s*m1,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-O1" no-opts "-g" no-opts "-funroll-loops" } } } } */, /* { dg-final { scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e32,\s*m1,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-O1" no-opts "-g" no-opts "-funroll-loops" } } } } */.
