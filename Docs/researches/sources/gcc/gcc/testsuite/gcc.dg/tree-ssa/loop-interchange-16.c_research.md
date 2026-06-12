# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-interchange-16.c

## Purpose
This test exercises GCC tree-SSA loop interchange behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: loops interchanged in linterchange in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: s231(int iterations). Declared helpers or externals: dummy(double *, double *). Global state under optimization pressure: aa[LEN_2D][LEN_2D], bb[LEN_2D][LEN_2D]. Macros shaping the scenario: LEN_2D.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 3 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O3 -fdump-tree-linterchange-details. Preprocessor control points include LEN_2D. External or forward-declared call surfaces include dummy(double *, double *).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from linterchange. Primary harness assertions include tree-dump: loops interchanged in linterchange. Embedded comments narrow the expected optimizer contract, for example: PR/101280.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around loop with data dependency.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O3 -fdump-tree-linterchange-details. Verification signals: tree-dump: loops interchanged in linterchange.
