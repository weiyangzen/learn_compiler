# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-value-5.c

## Purpose
This test exercises GCC tree-SSA value-based PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/114894. The expected proof point is the presence or absence of tree-dump-not: goto in phiopt2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: fmul1(int a, int b), fand1(int a, int b), fdiv1(int a, int b). Declared helpers or externals: g(int).

## Control Flow
The file defines 3 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 2 explicit conditional(s), 5 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O -fdump-tree-phiopt2 -fdump-tree-phiopt3 -fdump-tree-optimized -fno-tree-sink. External or forward-declared call surfaces include g(int).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiopt2, phiopt3, optimized. Primary harness assertions include tree-dump-not: goto in phiopt2; tree-dump-not: goto in phiopt3. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/114894.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Phi-OPT should be able to optimize these without sinking being invoked..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O -fdump-tree-phiopt2 -fdump-tree-phiopt3 -fdump-tree-optimized -fno-tree-sink. Verification signals: tree-dump-not: goto in phiopt2; tree-dump-not: goto in phiopt3; tree-dump-not: goto in optimized.
