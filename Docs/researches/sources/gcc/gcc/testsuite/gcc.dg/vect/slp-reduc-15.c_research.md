# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-reduc-15.c

## Purpose
Acts as a compile-only loop-aware SLP reduction test regression. The source is meant to drive GCC into a specific vectorizer transformation or dump message without needing to run a binary. It validates loop-aware SLP handling of parallel accumulators or reductions while preserving the required fold order and semantics.

## Important APIs/Data Structures
- Named functions in the file are `foo`
- Key file-scope state includes `/* { dg-do compile { target { x86 || aarch64-*-* } } } */ /* { dg-additional-options "-fgimple" } */ /* { dg-additional-options "-mavx2" { target x86 } } */ /* { dg-additional-options "-march=armv8.2-a+sve" { target aarch64-*-* } } */ /* Test that SLP reduction vectorization handles commutative operand swap for .COND_ADD in multi-lane SLP where the reduction operand appears at arg1 in some lanes and arg2 in others. If-conversion can generate COND_ADD with mixed reduction operand positions. Without the IFN commutative swap fix, the multi-lane SLP group would be rejected with "different reduc_idx N instead of M". */ float cond_arr[1024];`; `float data_a[1024];`; `float data_b[1024];`; `float data_c[1024];`; `float data_d[1024];`.
- The important IR-level structure is the lowered reduction function `foo`, which uses PHI nodes, explicit temporaries, and basic-block labels to model a four-lane accumulation pattern that the vectorizer should recognize as one SLP instance.

## Control Flow
- The source is written in GIMPLE form, so the key control flow is explicit basic blocks, PHI nodes, and gotos rather than C loops. GCC is expected to reconstruct the reduction pattern from that lowered IR.

## Dependencies
- The testcase also relies on explicit compiler flags or add-options directives such as `dg-additional-options "-fgimple"`; `dg-additional-options "-mavx2" { target x86 }`; `dg-additional-options "-march=armv8.2-a+sve" { target aarch64-*-* }`.

## Integration Points
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.

## Risks
- Because the input is hand-written GIMPLE, it is tightly coupled to GCC IR syntax and pass ordering. Front-end or dump-format changes can break the test without changing optimization capability.

## Test/Build Signals
- Mode is defined by `dg-do compile { target { x86 || aarch64-*-* } }`.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump "swapped operands to match def types in" "vect" }`; `dg-final { scan-tree-dump-times "vectorizing stmts using SLP" 4 "vect" }`
