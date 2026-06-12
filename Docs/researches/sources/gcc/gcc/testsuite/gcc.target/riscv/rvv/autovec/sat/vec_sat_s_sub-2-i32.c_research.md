# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/sat/vec_sat_s_sub-2-i32.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec_sat_s_sub-2-i32.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/sat`. DejaGNU drives it as a `compile` case, and the embedded directives define the expected RVV-specific outcome. It exists to lock down signed saturating subtraction autovectorization. Scenario-shaping compiler options include -march=rv64gcv -mabi=lp64d -ftree-vectorize -fdump-tree-optimized.

## Important APIs/data structures
- Direct include dependencies that provide the effective API: "vec_sat_arith.h".

## Control flow
- The file keeps control flow shallow so one vectorizer or backend transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as vssub\.vv, .SAT_SUB, so DejaGNU performs the last observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv64gcv -mabi=lp64d -ftree-vectorize -fdump-tree-optimized.
- Source-level include dependencies: "vec_sat_arith.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vssub\.vv, .SAT_SUB, which couples the testcase to RVV instruction selection or vectorizer recognition.
- It also depends on neighboring fixture headers such as "vec_sat_arith.h", which provide shared macros, data arrays, or generic run harnesses.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vssub\.vv, .SAT_SUB while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI or data-dependent bugs can stay invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=rv64gcv -mabi=lp64d -ftree-vectorize -fdump-tree-optimized.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times ".SAT_SUB " 1 "optimized" { target { any-opts, /* { dg-final { scan-tree-dump-times ".SAT_SUB " 2 "optimized" { target { any-opts, /* { dg-final { scan-assembler-times {vssub\.vv} 1 } } */.
