# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-51.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: negate_expr (2x) in phiopt2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f_long(long a), f_ll(long long a).

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 2 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-phiopt2-raw.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiopt2. Primary harness assertions include tree-dump-times: negate_expr (2x) in phiopt2; tree-dump-not: gimple_cond < in phiopt2. Embedded comments narrow the expected optimizer contract, for example: Try the same pattern with different integer types..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Try the same pattern with different integer types..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-phiopt2-raw. Verification signals: tree-dump-times: negate_expr (2x) in phiopt2; tree-dump-not: gimple_cond < in phiopt2.
