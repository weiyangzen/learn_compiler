# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/slp-mask-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `slp-mask-1.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec`. DejaGNU drives it as a `compile` case, and the embedded directives define the expected RVV-specific outcome. It exists to lock down SLP vectorization of mixed-width compare masks. Scenario-shaping compiler options include -std=gnu99 -O3 -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=scalable -fdump-tree-slp-details.

## Important APIs/data structures
- GCC attributes participating in semantics or optimization: noipa.

## Control flow
- The file keeps control flow shallow so one vectorizer or backend transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as vectorizing stmts using SLP, so DejaGNU performs the last observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -std=gnu99 -O3 -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=scalable -fdump-tree-slp-details.
- Attribute parsing or optimization decisions depend on GCC honoring: noipa.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vectorizing stmts using SLP, which couples the testcase to RVV instruction selection or vectorizer recognition.
- Attribute handling is part of the contract through noipa.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vectorizing stmts using SLP while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI or data-dependent bugs can stay invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -std=gnu99 -O3 -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=scalable -fdump-tree-slp-details.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "vectorizing stmts using SLP" 1 "slp2" } } */.
