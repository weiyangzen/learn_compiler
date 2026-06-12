# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-32.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: Executing store motion of (3x) in lim2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: test1(void), test2(void), test3(struct a *A). Declared helpers or externals: bla(void). Global state under optimization pressure: x, a[100]. User-defined aggregates: struct a.

## Control Flow
The file defines 3 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 3 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-lim2-details. External or forward-declared call surfaces include bla(void).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from lim2. Primary harness assertions include tree-dump-times: Executing store motion of (3x) in lim2. Embedded comments narrow the expected optimizer contract, for example: We should perform store motion here..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around But we should here (using base + offset analysis)..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-lim2-details. Verification signals: tree-dump-times: Executing store motion of (3x) in lim2.
