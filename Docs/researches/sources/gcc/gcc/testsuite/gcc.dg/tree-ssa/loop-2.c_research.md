# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-2.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times:  \\* \[^\\n\\r\]*= (0x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: xxx(void). User-defined aggregates: struct bla.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-optimized. Target gating comes from size32plus.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times:  \\* \[^\\n\\r\]*= (0x) in optimized; tree-dump-times: \[^\\n\\r\]*= \\*  (0x) in optimized. Embedded comments narrow the expected optimizer contract, for example: A test for strength reduction and induction variable elimination..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around The induction variable comparison with 99 should be eliminated and replaced by comparison of one of the newly created ivs..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-optimized. Verification signals: tree-dump-times:  \\* \[^\\n\\r\]*= (0x) in optimized; tree-dump-times: \[^\\n\\r\]*= \\*  (0x) in optimized; tree-dump-times:  \\* 17 (0x) in optimized; tree-dump-times:  \\+ 17 (1x) in optimized.
