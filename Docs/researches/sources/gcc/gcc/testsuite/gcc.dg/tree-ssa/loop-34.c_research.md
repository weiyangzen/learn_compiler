# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-34.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: Executing store motion of r (6x) in lim2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(int n). Global state under optimization pressure: r[6].

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-lim2-details.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from lim2. Primary harness assertions include tree-dump-times: Executing store motion of r (6x) in lim2.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-lim2-details. Verification signals: tree-dump-times: Executing store motion of r (6x) in lim2.
