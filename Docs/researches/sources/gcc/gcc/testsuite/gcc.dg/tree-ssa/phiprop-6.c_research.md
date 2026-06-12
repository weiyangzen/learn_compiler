# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phiprop-6.c

## Purpose
This test exercises GCC tree-SSA PHI propagation behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/116835. The expected proof point is the presence or absence of tree-dump-not: Removing dead stmt: in phiprop1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: bar(int c). Declared helpers or externals: __attribute__((weak)). Global state under optimization pressure: b.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as bar, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-phiprop-details. External or forward-declared call surfaces include __attribute__((weak)).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiprop1. Primary harness assertions include tree-dump-not: Removing dead stmt: in phiprop1; tree-dump-not: Inserting PHI for result of load in phiprop1. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/116835.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around The weak load is conditional with the loop so we cannot make it unconditional..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-phiprop-details. Verification signals: tree-dump-not: Removing dead stmt: in phiprop1; tree-dump-not: Inserting PHI for result of load in phiprop1.
