# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-36.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: if  (2x) in phiopt1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f0(int A), f1(int A), f2(int A), f3(int A), f4(int A), f5(int A).

## Control Flow
The file defines 6 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 6 explicit conditional(s), 12 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-phiopt.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiopt1, phiopt2. Primary harness assertions include tree-dump-times: if  (2x) in phiopt1; tree-dump-not: if  in phiopt2. Embedded comments narrow the expected optimizer contract, for example: f4 and f5 are not allowed to be optimized in early phi-opt..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around A < 0? A : -A same as -abs (A).

## Test/Build Signals
Compiler configuration: -O2 -fdump-tree-phiopt. Verification signals: tree-dump-times: if  (2x) in phiopt1; tree-dump-not: if  in phiopt2.
