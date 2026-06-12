# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/modref-dse-5.c

## Purpose
This test exercises GCC tree-SSA mod/ref-assisted dead store elimination behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: Deleted dead store: wrap in dse1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: kill_me(struct a *a), wrap(int b, struct a *a), my_pleasure(struct a *a), wrap2(int b, struct a *a), set(struct a *a). User-defined aggregates: struct a.

## Control Flow
The file defines 5 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 3 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-dse1-details.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from dse1. Primary harness assertions include tree-dump: Deleted dead store: wrap in dse1.

## Risks
Volatile accesses or noinline attributes are used to pin side effects and can make the test sensitive to inter-pass scheduling changes.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-dse1-details. Verification signals: tree-dump: Deleted dead store: wrap in dse1.
