# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-reduc-13.c

## Purpose
Acts as a compile-only loop-aware SLP reduction test regression. The source is meant to drive GCC into a specific vectorizer transformation or dump message without needing to run a binary. It validates loop-aware SLP handling of parallel accumulators or reductions while preserving the required fold order and semantics.

## Important APIs/Data Structures
- Named functions in the file are `foo`
- Key file-scope state includes `/* { dg-do compile } */ /* { dg-require-effective-target vect_int } */ /* { dg-additional-options "-fgimple" } */ int q[2];`.
- The important IR-level structure is the lowered reduction function `foo`, which uses PHI nodes, explicit temporaries, and basic-block labels to model a four-lane accumulation pattern that the vectorizer should recognize as one SLP instance.

## Control Flow
- The source is written in GIMPLE form, so the key control flow is explicit basic blocks, PHI nodes, and gotos rather than C loops. GCC is expected to reconstruct the reduction pattern from that lowered IR.

## Dependencies
- Target gating depends on `dg-require-effective-target vect_int`
- The testcase also relies on explicit compiler flags or add-options directives such as `dg-additional-options "-fgimple"`.

## Integration Points
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.

## Risks
- Because the input is hand-written GIMPLE, it is tightly coupled to GCC IR syntax and pass ordering. Front-end or dump-format changes can break the test without changing optimization capability.

## Test/Build Signals
- Mode is defined by `dg-do compile`.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump "SLP discovery of size 2 reduction group succeeded" "vect" }`
