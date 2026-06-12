# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/negate.c

## Purpose
This test exercises GCC tree-SSA negation and nonzero canonicalization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: \\+ (1x) in reassoc1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(int a, int b).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-reassoc1.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from reassoc1. Primary harness assertions include tree-dump-times: \\+ (1x) in reassoc1. Embedded comments narrow the expected optimizer contract, for example: We tested for reassociation to -(a + b) on the following which isn't a transform that makes things cheaper. With reassoc no longer applying to types with undefined overflow we lost this transform. int g (int a, int b) { int x = -a; int y = x - b; return y; }.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around There should be an addition now..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-reassoc1. Verification signals: tree-dump-times: \\+ (1x) in reassoc1.
