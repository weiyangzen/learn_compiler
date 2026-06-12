# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-20.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: MAX_EXPR (2x) in phiopt1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(unsigned int num), g(unsigned int num), h(int num), i(int num).

## Control Flow
The file defines 4 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O -fdump-tree-phiopt1.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiopt1. Primary harness assertions include tree-dump-times: MAX_EXPR (2x) in phiopt1; tree-dump-times: MIN_EXPR (2x) in phiopt1.

## Risks
The scenario depends on boundary integer semantics, so signed overflow modeling and front-end type limits are part of the regression surface.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O -fdump-tree-phiopt1. Verification signals: tree-dump-times: MAX_EXPR (2x) in phiopt1; tree-dump-times: MIN_EXPR (2x) in phiopt1.
