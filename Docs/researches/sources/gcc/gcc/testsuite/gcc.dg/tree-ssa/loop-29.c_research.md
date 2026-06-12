# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-29.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR 31885. The expected proof point is the presence or absence of tree-dump-not: if in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo(struct s *p). User-defined aggregates: struct s.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-not: if in optimized. Embedded comments narrow the expected optimizer contract, for example: PR 31885.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around PR 31885.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized. Verification signals: tree-dump-not: if in optimized.
