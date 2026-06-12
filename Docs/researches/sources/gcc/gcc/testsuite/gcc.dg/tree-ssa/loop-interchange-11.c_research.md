# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-interchange-11.c

## Purpose
This test exercises GCC tree-SSA loop interchange behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-not: Loop_pair<outer:., inner:.> is interchanged in linterchange in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: simple_reduc_1(int n, int *p). Global state under optimization pressure: a[M][M], b[M][M]. Macros shaping the scenario: M.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 2 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -floop-interchange -fdump-tree-linterchange-details. Target gating comes from size20plus, /* { dg-skip-if "too big data segment" { visium-*-* } } */. Preprocessor control points include M.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from linterchange. Primary harness assertions include tree-dump-not: Loop_pair<outer:., inner:.> is interchanged in linterchange.

## Risks
Target-specific skipping indicates architecture or ABI variance can change dump text or symbol accounting.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -floop-interchange -fdump-tree-linterchange-details. Verification signals: tree-dump-not: Loop_pair<outer:., inner:.> is interchanged in linterchange.
