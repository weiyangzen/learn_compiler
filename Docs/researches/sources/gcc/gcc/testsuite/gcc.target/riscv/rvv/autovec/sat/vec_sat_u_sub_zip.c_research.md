# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/sat/vec_sat_u_sub_zip.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec_sat_u_sub_zip.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/sat`. DejaGNU drives it as a `compile` case, and the embedded directives define the expected RVV-specific outcome. It exists to lock down unsigned saturating subtract on zipped or packed inputs. Scenario-shaping compiler options include -march=rv64gcv -mabi=lp64d -fdump-tree-optimized.

## Important APIs/data structures
- Direct include dependencies that provide the effective API: "vec_sat_arith.h".

## Control flow
- The file keeps control flow shallow so one vectorizer or backend transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as vssubu\.vv, vnclipu\.wi, .SAT_SUB, so DejaGNU performs the last observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv64gcv -mabi=lp64d -fdump-tree-optimized.
- Source-level include dependencies: "vec_sat_arith.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vssubu\.vv, vnclipu\.wi, .SAT_SUB, which couples the testcase to RVV instruction selection or vectorizer recognition.
- It also depends on neighboring fixture headers such as "vec_sat_arith.h", which provide shared macros, data arrays, or generic run harnesses.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vssubu\.vv, vnclipu\.wi, .SAT_SUB while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI or data-dependent bugs can stay invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=rv64gcv -mabi=lp64d -fdump-tree-optimized.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times ".SAT_SUB " 6 "optimized" { target { any-opts, /* { dg-final { scan-tree-dump-times ".SAT_SUB " 2 "optimized" { target { any-opts, /* { dg-final { scan-assembler-times {vssubu\.vv} 3 { target { any-ops, /* { dg-final { scan-assembler-times {vssubu\.vv} 1 { target { any-ops, /* { dg-final { scan-assembler-times {vnclipu\.wi} 2 } } */.
