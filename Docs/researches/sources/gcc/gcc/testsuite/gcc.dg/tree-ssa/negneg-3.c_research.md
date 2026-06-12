# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/negneg-3.c

## Purpose
This test exercises GCC tree-SSA negation and nonzero canonicalization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: negate_expr (6x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Macros shaping the scenario: DEF.

## Control Flow
The file defines 0 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O -frounding-math -fdump-tree-optimized-raw. Preprocessor control points include DEF.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times: negate_expr (6x) in optimized; tree-dump-times: negate_expr (4x) in optimized. Embedded comments narrow the expected optimizer contract, for example: This assumes that long long is strictly larger than int.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around This assumes that long long is strictly larger than int.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O -frounding-math -fdump-tree-optimized-raw. Verification signals: tree-dump-times: negate_expr (6x) in optimized; tree-dump-times: negate_expr (4x) in optimized.
