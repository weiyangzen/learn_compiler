# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-interchange-1.c

## Purpose
This test exercises GCC tree-SSA loop interchange behavior in a small run-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: Loop_pair<outer:., inner:.> is interchanged (1x) in linterchange in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo(int N, int *res), main(void). Declared helpers or externals: abort(). Global state under optimization pressure: u[1782225]. Macros shaping the scenario: DEBUG.

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 4 loop construct(s), 3 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as abort, foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -floop-interchange -fassociative-math -fno-signed-zeros -fno-trapping-math -fdump-tree-linterchange-details. Target gating comes from size32plus, /* { dg-skip-if "too big data segment" { visium-*-* } } */. Headers referenced directly are <stdio.h>. Preprocessor control points include DEBUG. External or forward-declared call surfaces include abort().

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from linterchange. Because the harness executes the binary, semantic correctness is checked in addition to textual optimization evidence. Primary harness assertions include tree-dump-times: Loop_pair<outer:., inner:.> is interchanged (1x) in linterchange. Embedded comments narrow the expected optimizer contract, for example: Copied from graphite/interchange-4.c.

## Risks
Target-specific skipping indicates architecture or ABI variance can change dump text or symbol accounting. Volatile accesses or noinline attributes are used to pin side effects and can make the test sensitive to inter-pass scheduling changes. Runtime-checking variants can fail either because of a misoptimization or because the optimizer no longer reaches the intended canonical form. Developer notes also signal fragility around Copied from graphite/interchange-4.c.

## Test/Build Signals
Build mode: run. Compiler configuration: -O2 -floop-interchange -fassociative-math -fno-signed-zeros -fno-trapping-math -fdump-tree-linterchange-details. Verification signals: tree-dump-times: Loop_pair<outer:., inner:.> is interchanged (1x) in linterchange.
