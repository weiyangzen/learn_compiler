# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/minmax-25.c

## Purpose
This test exercises GCC tree-SSA min/max tree folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/111349. The expected proof point is the presence or absence of tree-dump-times: return a; (2x) in original in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: test1(int a, int b), test1_(int a, int b). Declared helpers or externals: f(), g().

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 2 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-optimized -fdump-tree-original. External or forward-declared call surfaces include f(), g().

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from original, optimized. Primary harness assertions include tree-dump-times: return a; (2x) in original; tree-dump-not:  MAX_EXPR  in original. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/111349.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around test1 and test1_ should be able to optimize to `return a;` during fold..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-optimized -fdump-tree-original. Verification signals: tree-dump-times: return a; (2x) in original; tree-dump-not:  MAX_EXPR  in original; tree-dump-times: return a (2x) in optimized.
