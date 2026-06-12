# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/pow_fold_1.c

## Purpose
This test exercises GCC tree-SSA math builtin folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-not: link_error in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Declared helpers or externals: link_error(void). Macros shaping the scenario: POW1OVER, POW0, TEST_ALL.

## Control Flow
The file defines 0 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 3 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -Ofast -fdump-tree-optimized -fexcess-precision=16. Target gating comes from float16_runtime, c99_runtime. Preprocessor control points include POW1OVER, POW0, TEST_ALL. External or forward-declared call surfaces include link_error(void).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-not: link_error in optimized.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -Ofast -fdump-tree-optimized -fexcess-precision=16. Verification signals: tree-dump-not: link_error in optimized.
