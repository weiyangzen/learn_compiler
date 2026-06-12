# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-17.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: # of iterations 1, bounded by 1 in sccp in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo(int *p).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O -fdump-tree-sccp-details.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from sccp. Primary harness assertions include tree-dump: # of iterations 1, bounded by 1 in sccp. Embedded comments narrow the expected optimizer contract, for example: To determine the number of iterations in this loop we need to fold p_4 + 4B > p_4 + 8B to false. This transformation has caused troubles in the past due to overflow issues..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around To determine the number of iterations in this loop we need to fold p_4 + 4B > p_4 + 8B to false. This transformation has caused troubles in the past due to overflow issues..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O -fdump-tree-sccp-details. Verification signals: tree-dump: # of iterations 1, bounded by 1 in sccp.
