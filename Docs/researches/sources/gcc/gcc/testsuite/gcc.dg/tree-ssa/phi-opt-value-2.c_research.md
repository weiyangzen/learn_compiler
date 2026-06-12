# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-value-2.c

## Purpose
This test exercises GCC tree-SSA value-based PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: goto (2x) in phiopt2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(int a, int b, int c), rot(unsigned x, int n).

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 2 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O -fdump-tree-phiopt2 -fdump-tree-optimized -fno-tree-sink.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiopt2, optimized. Primary harness assertions include tree-dump-times: goto (2x) in phiopt2; tree-dump-times: goto (2x) in optimized. Embedded comments narrow the expected optimizer contract, for example: Phi-OPT should be able to optimize this without sinking being invoked..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Phi-OPT should be able to optimize this without sinking being invoked..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O -fdump-tree-phiopt2 -fdump-tree-optimized -fno-tree-sink. Verification signals: tree-dump-times: goto (2x) in phiopt2; tree-dump-times: goto (2x) in optimized.
