# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/narrow-bool-eq.c

## Purpose
This test exercises GCC tree-SSA narrowing compare simplification behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: \\^ (2x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: is_even(u32 a), same_evenness(u32 a, u32 b), diff_evenness(u32 a, u32 b).

## Control Flow
The file defines 3 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 3 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times: \\^ (2x) in optimized. Embedded comments narrow the expected optimizer contract, for example: Verify the fix for PR112533 at -O2. (~a & 1) == (~b & 1) is lowered via inlining to (bool)(~a) == (bool)(~b), then existing forwprop rules cancel the NOTs giving (bool)(a) == (bool)(b), which this rule simplifies to (bool)(a ^ b) == 0..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Verify XOR form is produced..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized. Verification signals: tree-dump-times: \\^ (2x) in optimized.
