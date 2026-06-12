# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-1.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of assembler-times: foo in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: xxx(void). Declared helpers or externals: foo(int x).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O1 -ftree-loop-ivcanon -funroll-loops -fdump-tree-ivcanon-details -fdump-tree-cunroll-details -fdump-tree-optimized, -O1 -ftree-loop-ivcanon -funroll-loops -fdump-tree-ivcanon-details -fdump-tree-cunroll-details -fdump-tree-optimized -mshort-calls, -O1 -ftree-loop-ivcanon -funroll-loops -fdump-tree-ivcanon-details -fdump-tree-cunroll-details -fdump-tree-optimized -msmall-exec. Target gating comes from /* { dg-skip-if "" { powerpc*-*-* } { "-mlongcall" } { "" } } */. External or forward-declared call surfaces include foo(int x).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from ivcanon, cunroll, optimized. Primary harness assertions include assembler-times: foo; tree-dump-times: Added canonical iv to loop 1, 4 iterations (1x) in ivcanon. Embedded comments narrow the expected optimizer contract, for example: -mlongcall will cause us to place &foo in the CTR register..

## Risks
Target-specific skipping indicates architecture or ABI variance can change dump text or symbol accounting. Assembler-count expectations are brittle across back ends, which is why several files carry target-specific exceptions. Developer notes also signal fragility around m68k sometimes puts the address in a register, depending on CPU and PIC..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -ftree-loop-ivcanon -funroll-loops -fdump-tree-ivcanon-details -fdump-tree-cunroll-details -fdump-tree-optimized, -O1 -ftree-loop-ivcanon -funroll-loops -fdump-tree-ivcanon-details -fdump-tree-cunroll-details -fdump-tree-optimized -mshort-calls, -O1 -ftree-loop-ivcanon -funroll-loops -fdump-tree-ivcanon-details -fdump-tree-cunroll-details -fdump-tree-optimized -msmall-exec. Verification signals: assembler-times: foo; tree-dump-times: Added canonical iv to loop 1, 4 iterations (1x) in ivcanon; tree-dump-times: loop with 4 iterations completely unrolled (1x) in cunroll; tree-dump-times: foo (5x) in optimized.
