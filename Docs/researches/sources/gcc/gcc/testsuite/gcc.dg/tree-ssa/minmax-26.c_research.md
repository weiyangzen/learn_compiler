# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/minmax-26.c

## Purpose
This test exercises GCC tree-SSA min/max tree folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/111348. The expected proof point is the presence or absence of tree-dump-times: MAX_EXPR <MAX_EXPR <a, b>, c> (2x) in original in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: test1(int a, int b, int c), test1_(int a, int b, int c).

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 2 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized -fdump-tree-original.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from original, optimized. Primary harness assertions include tree-dump-times: MAX_EXPR <MAX_EXPR <a, b>, c> (2x) in original; tree-dump-not: b > a in original. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/111348.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around test1 and test1_ should be able to optimize to `MAX_EXPR <MAX_EXPR <a, b>, c>;` during fold..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized -fdump-tree-original. Verification signals: tree-dump-times: MAX_EXPR <MAX_EXPR <a, b>, c> (2x) in original; tree-dump-not: b > a in original; tree-dump-not: a > b in original; tree-dump-times: MAX_EXPR  (4x) in optimized.
