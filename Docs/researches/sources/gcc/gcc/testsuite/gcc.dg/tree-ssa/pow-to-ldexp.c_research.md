# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/pow-to-ldexp.c

## Purpose
This test exercises GCC tree-SSA math builtin folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: __builtin_ldexp\  (7x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Macros shaping the scenario: TEST.

## Control Flow
The file defines 0 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 7 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Target gating comes from c99_runtime. Preprocessor control points include TEST.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times: __builtin_ldexp\  (7x) in optimized; tree-dump-times: __builtin_ldexpf\  (7x) in optimized.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Verification signals: tree-dump-times: __builtin_ldexp\  (7x) in optimized; tree-dump-times: __builtin_ldexpf\  (7x) in optimized; tree-dump-times: __builtin_ldexpl\  (7x) in optimized; tree-dump-times: __builtin_powi (0x) in optimized.
