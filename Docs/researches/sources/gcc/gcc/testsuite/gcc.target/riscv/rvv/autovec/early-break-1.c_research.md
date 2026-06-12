# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/early-break-1.c

## Purpose
Compile-only vectorizer test that exercises loops with early-break or early-return control flow and checks whether GCC still recognizes and lowers the pattern to the intended RVV mask/count sequence.

## Important APIs/Data Structures
- Functions defined here: unsigned test (unsigned x, int n)
- Macro layer drives most coverage: N
- `check-function-bodies` comments encode expected instruction patterns directly beside the source loop.
- Tree-dump scans act as a data structure for the test: the optimizer/vectorizer dump must contain or omit specific internal pattern names.

## Control Flow
- The core execution path is dominated by 1 `for` loop(s), which is what GCC’s RVV vectorizer is expected to recognize.
- Conditional behavior appears in 1 `if` site(s), usually modeling a masked lane update, predicated reduction, or early-exit condition.
- The loop contains an explicit `break`/early termination path, so vectorization must preserve both the data update order and the exit condition.
- An early `return` path is part of the reproducer, so the test is checking a vectorized pre-check/counting strategy rather than a naive straight-line transform.

## Dependencies
- DejaGnu directives define the execution mode and target contract: dg-do compile ; dg-options "-march=rv64gcv -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -fdump-tree-vect-details" 
- Target-specific compiler options bake in RVV feature expectations via: -march=rv64gcv -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -fdump-tree-vect-details

## Integration Points
- Its checks also integrate with GCC middle-end dumps or body matchers, not just final machine code.

## Risks
- Dump-based assertions depend on internal pass names and IR spellings, so compiler refactors can cause maintenance churn.

## Test/Build Signals
- Harness mode and options: dg-do compile ; dg-options "-march=rv64gcv -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -fdump-tree-vect-details" 
- Post-pass checks: check-function-bodies "**" ""; scan-tree-dump-times "LOOP VECTORIZED" 1 "vect"
- Local test constants shape coverage: N=803
