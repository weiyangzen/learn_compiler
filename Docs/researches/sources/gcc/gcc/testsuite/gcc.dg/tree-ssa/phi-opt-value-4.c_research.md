# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-value-4.c

## Purpose
This test exercises GCC tree-SSA value-based PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-not: if  in phiopt1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: fdiv(int a, int b), fmult(int a, int b), fand(int a, int b). Declared helpers or externals: constcall(int).

## Control Flow
The file defines 3 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 3 explicit conditional(s), 3 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-fre3 -fdump-tree-phiopt1 -fdump-tree-optimized. External or forward-declared call surfaces include constcall(int).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiopt1, fre3, optimized. Primary harness assertions include tree-dump-not: if  in phiopt1; tree-dump-times: constcall  (3x) in fre3. Embedded comments narrow the expected optimizer contract, for example: Should be able to optimize away the if statements in phiopt1..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around fre3 should be optimize each function to just `return constcall(a OP b) 2;`..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-fre3 -fdump-tree-phiopt1 -fdump-tree-optimized. Verification signals: tree-dump-not: if  in phiopt1; tree-dump-times: constcall  (3x) in fre3; tree-dump-times: constcall  (3x) in optimized.
