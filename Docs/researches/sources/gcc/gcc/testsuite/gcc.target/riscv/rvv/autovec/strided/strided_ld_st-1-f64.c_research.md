# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/strided/strided_ld_st-1-f64.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `strided_ld_st-1-f64.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/strided`. DejaGNU drives it as a `compile` case, and the embedded directives define the expected RVV-specific outcome. It exists to lock down strided load/store vectorization. Scenario-shaping compiler options include -march=rv64gcv -mabi=lp64d -mno-vector-strict-align -fno-vect-cost-model -fdump-tree-optimized.

## Important APIs/data structures
- Direct include dependencies that provide the effective API: "strided_ld_st.h".

## Control flow
- The file keeps control flow shallow so one vectorizer or backend transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as vlse64.v, vsse64.v, .MASK_LEN_STRIDED_LOAD, .MASK_LEN_STRIDED_STORE, so DejaGNU performs the last observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv64gcv -mabi=lp64d -mno-vector-strict-align -fno-vect-cost-model -fdump-tree-optimized.
- Source-level include dependencies: "strided_ld_st.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vlse64.v, vsse64.v, .MASK_LEN_STRIDED_LOAD, .MASK_LEN_STRIDED_STORE, which couples the testcase to RVV instruction selection or vectorizer recognition.
- It also depends on neighboring fixture headers such as "strided_ld_st.h", which provide shared macros, data arrays, or generic run harnesses.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vlse64.v, vsse64.v, .MASK_LEN_STRIDED_LOAD, .MASK_LEN_STRIDED_STORE while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI or data-dependent bugs can stay invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=rv64gcv -mabi=lp64d -mno-vector-strict-align -fno-vect-cost-model -fdump-tree-optimized.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times ".MASK_LEN_STRIDED_LOAD " 2 "optimized" { target { any-opts "-O3" } } } } */, /* { dg-final { scan-tree-dump-times ".MASK_LEN_STRIDED_STORE " 2 "optimized" { target { any-opts "-O3" } } } } */, /* { dg-final { scan-tree-dump-times ".MASK_LEN_STRIDED_LOAD " 1 "optimized" { target { any-opts "-O2" } } } } */, /* { dg-final { scan-tree-dump-times ".MASK_LEN_STRIDED_STORE " 1 "optimized" { target { any-opts "-O2" } } } } */, /* { dg-final { scan-assembler-times {vlse64.v} 1 } } */, /* { dg-final { scan-assembler-times {vsse64.v} 1 { target { any-opts "-O2" } } } } */, and 1 more.
