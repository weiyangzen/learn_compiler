# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-19.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to This tests strength reduction and choice of induction variables. The targets for this testcase are quite limited, as with different set of available addressing modes, the results may be quite different. The testcase comes from PR 29256 (and originally, the stream benchmark).. The expected proof point is the presence or absence of tree-dump-times: MEM\[^;\]*&a (1x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: tuned_STREAM_Copy(). Global state under optimization pressure: a[N],c[N].

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O3 -fno-tree-loop-distribute-patterns -fno-prefetch-loop-arrays -fdump-tree-optimized -fno-common. Target gating comes from nonpic.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times: MEM\[^;\]*&a (1x) in optimized; tree-dump-times: MEM\[^;\]*&c (1x) in optimized. Embedded comments narrow the expected optimizer contract, for example: This tests strength reduction and choice of induction variables. The targets for this testcase are quite limited, as with different set of available addressing modes, the results may be quite different. The testcase comes from PR 29256 (and originally, the stream benchmark)..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Check that the memory references are based on &a and &c, with appropriate offsets. Ideally, we would want each of them to appear once in the output. However, due to a bug in jump threading, we end up peeling one iteration from the loop, which creates an additional occurrence..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O3 -fno-tree-loop-distribute-patterns -fno-prefetch-loop-arrays -fdump-tree-optimized -fno-common. Verification signals: tree-dump-times: MEM\[^;\]*&a (1x) in optimized; tree-dump-times: MEM\[^;\]*&c (1x) in optimized.
