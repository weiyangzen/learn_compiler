# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-43.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/116890. The expected proof point is the presence or absence of tree-dump-not: if in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(_Bool a, _Bool b, int c).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 1 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-optimized.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-not: if in optimized; tree-dump-times: \[^\r\n\]*_\[0-9\]* = a_\[0-9\]*.D. & b_\[0-9\]*.D. (1x) in optimized. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/116890.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around The if should have been removed as the the conversion from bool to int should have been factored out..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-optimized. Verification signals: tree-dump-not: if in optimized; tree-dump-times: \[^\r\n\]*_\[0-9\]* = a_\[0-9\]*.D. & b_\[0-9\]*.D. (1x) in optimized; tree-dump-times: \[^\r\n\]*_\[0-9\]* = c_\[0-9\]*.D. != 0 (1x) in optimized.
