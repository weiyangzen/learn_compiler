# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-36.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-not: c\.array in dce3 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foobar(). User-defined aggregates: struct X.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 2 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-dce3.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from dce3. Primary harness assertions include tree-dump-not: c\.array in dce3. Embedded comments narrow the expected optimizer contract, for example: The temporary structure should have been promoted to registers by FRE after the loops have been unrolled by the early unrolling pass..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around The temporary structure should have been promoted to registers by FRE after the loops have been unrolled by the early unrolling pass..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-dce3. Verification signals: tree-dump-not: c\.array in dce3.
