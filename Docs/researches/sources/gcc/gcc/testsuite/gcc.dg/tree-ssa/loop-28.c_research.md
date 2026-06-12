# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-28.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: MEM (65x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo(int n). Global state under optimization pressure: x[100000].

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fno-tree-vectorize -fprefetch-loop-arrays -march=amdfam10 -fdump-tree-optimized -fdump-tree-aprefetch --param max-unrolled-insns=1000.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized, aprefetch. Primary harness assertions include tree-dump-times: MEM (65x) in optimized; tree-dump-times: i_.*= i_\[0-9\]*; (0x) in aprefetch. Embedded comments narrow the expected optimizer contract, for example: There should be 64 MEMs in the unrolled loop and one more in the copy of the loop for the rest of the iterations..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around There should be no i_a = i_b assignments..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fno-tree-vectorize -fprefetch-loop-arrays -march=amdfam10 -fdump-tree-optimized -fdump-tree-aprefetch --param max-unrolled-insns=1000. Verification signals: tree-dump-times: MEM (65x) in optimized; tree-dump-times: i_.*= i_\[0-9\]*; (0x) in aprefetch.
