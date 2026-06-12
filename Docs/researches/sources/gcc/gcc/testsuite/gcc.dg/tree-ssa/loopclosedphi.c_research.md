# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loopclosedphi.c

## Purpose
This test exercises GCC tree-SSA loop closed SSA PHI formation behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: Replacing (3x) in loopdone in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: t6(int qz, int wh).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 3 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O3 -fno-tree-ch -fno-unswitch-loops -w -fdump-tree-loopdone-details.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from loopdone. Primary harness assertions include tree-dump-times: Replacing (3x) in loopdone.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O3 -fno-tree-ch -fno-unswitch-loops -w -fdump-tree-loopdone-details. Verification signals: tree-dump-times: Replacing (3x) in loopdone.
