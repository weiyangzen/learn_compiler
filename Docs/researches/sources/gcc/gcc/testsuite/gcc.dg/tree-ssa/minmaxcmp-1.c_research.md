# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/minmaxcmp-1.c

## Purpose
This test exercises GCC tree-SSA min/max compare folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/111346. The expected proof point is the presence or absence of tree-dump-times: return 1; (2x) in original in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: test1(int a, int b), test1_(int a, int b), test2(int a, int b), test2_(int a, int b). Declared helpers or externals: f(), g().

## Control Flow
The file defines 4 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 2 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized -fdump-tree-original. External or forward-declared call surfaces include f(), g().

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from original, optimized. Primary harness assertions include tree-dump-times: return 1; (2x) in original; tree-dump-not:  MAX_EXPR  in original. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/111346.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around All of these should be optimized to just be the function calls and `return 1;`.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized -fdump-tree-original. Verification signals: tree-dump-times: return 1; (2x) in original; tree-dump-not:  MAX_EXPR  in original; tree-dump-times: return 1; (4x) in optimized; tree-dump-not:  MAX_EXPR  in optimized.
