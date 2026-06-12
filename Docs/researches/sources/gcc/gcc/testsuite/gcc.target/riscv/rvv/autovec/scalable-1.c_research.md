# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/scalable-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `scalable-1.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec`. DejaGNU drives it as a `compile` case, and the embedded directives define the expected RVV-specific outcome. It exists to lock down vectorization on scalable RVV targets. The visible callable surface in the file is f. Scenario-shaping compiler options include -march=rv32gc_zve64d -mabi=ilp32 -O3 -fno-vect-cost-model -mrvv-vector-bits=scalable -fdump-tree-vect-details.

## Important APIs/data structures
- Function definitions in the file: f.
- Direct include dependencies that provide the effective API: "riscv_vector.h".

## Control flow
- The file keeps control flow shallow so one vectorizer or backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `for` loop(s).
- Final validation is partly delegated to scan directives such as vectorized 1 loops in function, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are f.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv32gc_zve64d -mabi=ilp32 -O3 -fno-vect-cost-model -mrvv-vector-bits=scalable -fdump-tree-vect-details.
- Source-level include dependencies: "riscv_vector.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vectorized 1 loops in function, which couples the testcase to RVV instruction selection or vectorizer recognition.
- It also depends on neighboring fixture headers such as "riscv_vector.h", which provide shared macros, data arrays, or generic run harnesses.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vectorized 1 loops in function while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI or data-dependent bugs can stay invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=rv32gc_zve64d -mabi=ilp32 -O3 -fno-vect-cost-model -mrvv-vector-bits=scalable -fdump-tree-vect-details.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "vectorized 1 loops in function" 1 "vect" } } */.
