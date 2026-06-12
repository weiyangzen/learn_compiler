# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/narrow-integral-eq.c

## Purpose
This test exercises GCC tree-SSA narrowing compare simplification behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: \\^ (3x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: eq_uchar(unsigned int a, unsigned int b), ne_schar(int a, int b), eq_int_from_ll(long long a, long long b), eq_int_no_narrow(int a, int b), eq_widen(int a, int b).

## Control Flow
The file defines 5 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 5 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times: \\^ (3x) in optimized. Embedded comments narrow the expected optimizer contract, for example: Only narrowing integral cases should produce XOR form. eq_int_no_narrow and eq_widen should not match..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Only narrowing integral cases should produce XOR form. eq_int_no_narrow and eq_widen should not match..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized. Verification signals: tree-dump-times: \\^ (3x) in optimized.
