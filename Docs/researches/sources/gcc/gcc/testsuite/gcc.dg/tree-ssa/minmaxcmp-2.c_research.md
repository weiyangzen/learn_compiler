# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/minmaxcmp-2.c

## Purpose
This test exercises GCC tree-SSA min/max compare folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/111364. The expected proof point is the presence or absence of tree-dump: return a > b;|return b < a; in original in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: minlt(int a, int b), minge(int c, int d), maxgt(int e, int f), maxle(int x, int y). Macros shaping the scenario: min1, max1.

## Control Flow
The file defines 4 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-original. Preprocessor control points include min1, max1.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from original. Primary harness assertions include tree-dump: return a > b;|return b < a; in original; tree-dump: return c <= d;|return d <= c; in original. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/111364.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around PR tree-optimization/111364.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-original. Verification signals: tree-dump: return a > b;|return b < a; in original; tree-dump: return c <= d;|return d <= c; in original; tree-dump: return e < f;|return f > e; in original; tree-dump: return x >= y;|return y <= x; in original.
