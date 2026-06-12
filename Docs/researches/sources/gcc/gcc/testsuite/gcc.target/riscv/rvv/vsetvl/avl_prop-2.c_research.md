# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/avl_prop-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `avl_prop-2.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl`. DejaGNU drives it as a `compile` case, and the embedded directives define the RVV-specific pass condition. It exists to lock down AVL propagation between `vsetvl` producers and RVV intrinsic consumers. The file focuses on how GCC schedules or reuses `vsetvli` and `vsetivli` around RVV intrinsics rather than on broad algorithmic behavior. The visible callable surface in the file is zn. Scenario-shaping compiler options include -mrvv-vector-bits=scalable -march=rv64gc_zve32f -mabi=lp64d -O3 -mrvv-vector-bits=zvl -fno-thread-jumps.

## Important APIs/data structures
- Function definitions in the file: zn.
- File-scope objects or fixtures: zi.

## Control flow
- The source constructs one or more intrinsic kernels whose loads, stores, mask operations, and loop shapes force the `vsetvl` pass to make a specific configuration or reuse decision.
- Raw source flow-shaping constructs include 3 `for` loop(s), 3 `while` loop(s), 2 `if` condition(s).
- Final validation is partly delegated to scan directives such as vsetivli\tzero,\s*1, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are zn.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -mrvv-vector-bits=scalable -march=rv64gc_zve32f -mabi=lp64d -O3 -mrvv-vector-bits=zvl -fno-thread-jumps.
- The test family depends on `riscv_vector.h` intrinsics mapping cleanly into RVV builtins and on the VSETVL optimization pass preserving the intended AVL/value-flow relationship.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vsetivli\tzero,\s*1, which couples the testcase to RVV instruction selection, calling-convention lowering, or `vsetvl` optimization.
- These kernels integrate most directly with the middle-end and backend RVV pipeline because the observable result is the count and form of `vsetvli` or `vsetivli` instructions after optimization.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vsetivli\tzero,\s*1 while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can stay invisible if the emitted pattern still matches.
- Exact `vsetvli`/`vsetivli` counts can be sensitive to scheduler, vectorizer, or cleanup-pass improvements, which makes the tests good regressors but also somewhat brittle across intended backend tuning.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mrvv-vector-bits=scalable -march=rv64gc_zve32f -mabi=lp64d -O3 -mrvv-vector-bits=zvl -fno-thread-jumps.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {vsetivli\tzero,\s*1} 1 } } */.
