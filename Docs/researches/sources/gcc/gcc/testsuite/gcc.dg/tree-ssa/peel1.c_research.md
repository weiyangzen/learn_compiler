# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/peel1.c

## Purpose
This test exercises GCC tree-SSA loop peeling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: Loop 1 likely iterates at most 2 times. in cunroll in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: add(struct foo *a,int l). User-defined aggregates: struct foo.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O3 -fno-tree-vectorize -fdump-tree-cunroll-details-blocks.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from cunroll. Primary harness assertions include tree-dump: Loop 1 likely iterates at most 2 times. in cunroll; tree-dump: Peeled loop 1, 3 times. in cunroll.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O3 -fno-tree-vectorize -fdump-tree-cunroll-details-blocks. Verification signals: tree-dump: Loop 1 likely iterates at most 2 times. in cunroll; tree-dump: Peeled loop 1, 3 times. in cunroll; tree-dump-not: Invalid sum in cunroll.
