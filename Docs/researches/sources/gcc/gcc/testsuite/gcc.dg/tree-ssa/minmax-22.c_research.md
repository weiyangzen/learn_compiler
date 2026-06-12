# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/minmax-22.c

## Purpose
This test exercises GCC tree-SSA min/max tree folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: MAX_EXPR (1x) in phiopt2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(int num).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 1 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as __builtin_unreachable, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-phiopt2.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiopt2. Primary harness assertions include tree-dump-times: MAX_EXPR (1x) in phiopt2. Embedded comments narrow the expected optimizer contract, for example: In phiopt2 with the range information, this should be turned into a MAX_EXPR..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around In phiopt2 with the range information, this should be turned into a MAX_EXPR..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-phiopt2. Verification signals: tree-dump-times: MAX_EXPR (1x) in phiopt2.
