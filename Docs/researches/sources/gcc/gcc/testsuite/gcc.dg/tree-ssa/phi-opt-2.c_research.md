# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-2.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-not: if in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f1(_Bool a, _Bool b).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 2 explicit conditional(s), 3 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-optimized --param logical-op-non-short-circuit=0.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-not: if in optimized; tree-dump-times:  &  (1x) in optimized. Embedded comments narrow the expected optimizer contract, for example: There should be no if statements and be fold into just return a & b. This can be done without ifcombine but in phiopt where a ? b : 0 is converted into a & b..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around There should be no if statements and be fold into just return a & b. This can be done without ifcombine but in phiopt where a ? b : 0 is converted into a & b..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-optimized --param logical-op-non-short-circuit=0. Verification signals: tree-dump-not: if in optimized; tree-dump-times:  &  (1x) in optimized.
