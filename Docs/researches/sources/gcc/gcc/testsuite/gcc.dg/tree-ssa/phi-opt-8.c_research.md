# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-8.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-not: if in phiopt2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(int t, int c). Declared helpers or externals: g(int,int).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 1 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O -fdump-tree-optimized -fdump-tree-phiopt2. External or forward-declared call surfaces include g(int,int).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiopt2, optimized. Primary harness assertions include tree-dump-not: if in phiopt2; tree-dump: g .t_\[0-9\]*.D., in optimized. Embedded comments narrow the expected optimizer contract, for example: This testcase should be reduced to e = t; d = t != 0; in phiopt1 but currently is not as PHI-OPT does not reduce the t PHI as we have two phis. Note this is fixed with http://gcc.gnu.org/ml/gcc-patches/2012-01/msg01195.html ..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around This testcase should be reduced to e = t; d = t != 0; in phiopt1 but currently is not as PHI-OPT does not reduce the t PHI as we have two phis. Note this is fixed with http://gcc.gnu.org/ml/gcc-patches/2012-01/msg01195.html ..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O -fdump-tree-optimized -fdump-tree-phiopt2. Verification signals: tree-dump-not: if in phiopt2; tree-dump: g .t_\[0-9\]*.D., in optimized; tree-dump-not: PHI in optimized.
