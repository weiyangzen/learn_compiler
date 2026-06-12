# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-15.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to We should not have ABS_EXPR but ABSU_EXPR instead.. The expected proof point is the presence or absence of tree-dump-not: ABS_EXPR in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo(int i).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 1 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-not: ABS_EXPR in optimized; tree-dump: ABSU in optimized. Embedded comments narrow the expected optimizer contract, for example: We should not have ABS_EXPR but ABSU_EXPR instead..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around We should not have ABS_EXPR but ABSU_EXPR instead..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized. Verification signals: tree-dump-not: ABS_EXPR in optimized; tree-dump: ABSU in optimized.
