# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/modref-dse-2.c

## Purpose
This test exercises GCC tree-SSA mod/ref-assisted dead store elimination behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: Deleted dead store: init in dse2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: init(struct a*a), use(struct a*a), main(void). User-defined aggregates: struct a.

## Control Flow
The file defines 3 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 1 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-dse2-details.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from dse2. Primary harness assertions include tree-dump: Deleted dead store: init in dse2. Embedded comments narrow the expected optimizer contract, for example: Only DSE2 is tracking live bytes needed to figure out that store to c is also dead above..

## Risks
Volatile accesses or noinline attributes are used to pin side effects and can make the test sensitive to inter-pass scheduling changes. Developer notes also signal fragility around Only DSE2 is tracking live bytes needed to figure out that store to c is also dead above..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-dse2-details. Verification signals: tree-dump: Deleted dead store: init in dse2.
