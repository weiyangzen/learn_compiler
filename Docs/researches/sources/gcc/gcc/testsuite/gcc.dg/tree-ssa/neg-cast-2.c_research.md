# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/neg-cast-2.c

## Purpose
This test exercises GCC tree-SSA negation and nonzero canonicalization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to part of PR tree-optimization/108397. The expected proof point is the presence or absence of tree-dump: return -1; in fre1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo(unsigned char o).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-fre1 -fdump-tree-optimized.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from fre1, optimized. Primary harness assertions include tree-dump: return -1; in fre1; tree-dump-not:  -\[^1\] in fre1. Embedded comments narrow the expected optimizer contract, for example: part of PR tree-optimization/108397.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around FRE does not remove all dead statements so a few negate expressions are left behind..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-fre1 -fdump-tree-optimized. Verification signals: tree-dump: return -1; in fre1; tree-dump-not:  -\[^1\] in fre1; tree-dump: return -1; in optimized; tree-dump-not:  -  in optimized.
