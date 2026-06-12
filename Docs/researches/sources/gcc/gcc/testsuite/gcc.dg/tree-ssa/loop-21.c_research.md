# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-21.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/30322. The expected proof point is the presence or absence of tree-dump-times: ~ (0x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo(int f0, int f1, int e0, int e1). Declared helpers or externals: op(int, int).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 2 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized. External or forward-declared call surfaces include op(int, int).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times: ~ (0x) in optimized. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/30322.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around PR tree-optimization/30322.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized. Verification signals: tree-dump-times: ~ (0x) in optimized.
