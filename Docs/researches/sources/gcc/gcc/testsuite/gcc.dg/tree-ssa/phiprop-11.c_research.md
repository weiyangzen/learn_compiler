# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phiprop-11.c

## Purpose
This test exercises GCC tree-SSA PHI propagation behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/123120. The expected proof point is the presence or absence of tree-dump-not: Inserting PHI for result of load in phiprop1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: g(struct s1 i, struct s1 *d, struct s1 *e). Declared helpers or externals: f(int *). User-defined aggregates: struct s1.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 1 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fno-tree-sra -fdump-tree-phiprop-details. External or forward-declared call surfaces include f(int *).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiprop1, phiprop2. Primary harness assertions include tree-dump-not: Inserting PHI for result of load in phiprop1; tree-dump-not: Inserting PHI for result of load in phiprop2. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/123120.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Make sure the load d conflicts with the store to d so that phiprop does not move the store into conditionals..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fno-tree-sra -fdump-tree-phiprop-details. Verification signals: tree-dump-not: Inserting PHI for result of load in phiprop1; tree-dump-not: Inserting PHI for result of load in phiprop2.
